# A2A Protocol Extension: Live Audio (v1 Draft)

- **URI:** `https://github.com/a2aproject/experimental-ext-live-audio/tree/main/v1`
- **Status:** Experimental draft. Discussion: [a2aproject/A2A#2441](https://github.com/a2aproject/A2A/issues/2441)

This file has two sections for now: activation and the playback report. The sections on interruption, on the declaration of audio formats and on turn structure are not written yet.

## 1. Activation

An agent that uses this extension lists the URI in `capabilities.extensions` of its Agent Card. The agent must also set `capabilities.streaming` and `capabilities.userArtifacts` to `true`, because the playback report travels on a client-written artifact on the live stream.

A client that uses this extension puts the URI in the `A2A-Extensions` service parameter. A client MUST NOT send a playback report to an agent that does not list the extension.

## 2. Playback report

### 2.1 Problem

An agent sends audio much faster than a client plays it. When the listener starts to speak before the audio ends, the client stops playback and discards the audio that is left. After that, the agent has the full text of its reply, but the listener heard only a part of it. Only the client knows where playback stopped.

Example. The agent sends artifact `a-17`, about 6 seconds of audio: "Your flight leaves at 6:40 from gate B12, and I have also moved your hotel booking to Friday." The listener speaks after "gate B12" and says "yes, do that". The agent can only resolve "that" if it knows that the sentence about the hotel was not played.

### 2.2 The report

A playback report tells the agent how much of an agent audio artifact the client played. It is one JSON object:

| Field | Type | Rules |
|---|---|---|
| `artifactId` | string | REQUIRED. The `artifactId` of an audio artifact that the agent wrote in this task. |
| `status` | string | REQUIRED. One of `complete`, `partial`, `none`, `unknown`. |
| `playedMs` | integer | REQUIRED when `status` is `partial`. MUST NOT be present with a different status. |

- `complete`: the client received the last chunk of the artifact and played all the audio.
- `partial`: the client played the audio from the start up to `playedMs` and discarded the remainder.
- `none`: the client played no audio of the artifact.
- `unknown`: the client stopped playback and cannot tell where.

`playedMs` is media time in milliseconds from the start of the audio of the artifact. It counts only audio that left the output of the client. It is not the time since the first chunk arrived. Thus buffered audio and audio that arrived faster than real time do not change the value.

"Played" means that the audio was given to the consumer. The consumer can be a person at a loudspeaker or a different agent that takes the audio in real time.

### 2.3 How the client sends it

This version covers one case: the listener speaks, and the client sends that audio to the agent as a client-written artifact.

The client puts the reports in the `metadata` of a `TaskArtifactUpdateEvent` of that artifact. The metadata key is `https://github.com/a2aproject/experimental-ext-live-audio/tree/main/v1/playback`. The value is a list of reports. In the usual case the reports are on the update that opens the artifact. The request has no `message`. On the live stream, the request is the `request` of a `StreamRequest`:

```json
{
  "request": {
    "artifactUpdates": [{
      "taskId": "t-1",
      "contextId": "c-1",
      "artifact": {
        "artifactId": "u-18",
        "parts": [{ "raw": "<first audio chunk>", "mediaType": "audio/opus" }]
      },
      "metadata": {
        "https://github.com/a2aproject/experimental-ext-live-audio/tree/main/v1/playback": [
          { "artifactId": "a-17", "status": "partial", "playedMs": 2600 }
        ]
      }
    }]
  }
}
```

Rules for the client:

- When the listener speaks and the client stops playback of an agent audio artifact before its end, the client SHOULD send a report for that artifact.
- The client MUST NOT hold back the audio of the listener while it waits for the playback position. If the position is not available, the client sends the audio first. It sends the report on a later update of the same artifact, with `append` set to `true`.
- If the client has no audio of the listener yet, it MAY open the artifact with one part of zero bytes (`"raw": ""`) and put the report on that update.
- An update that carries only a report also needs one part, because an artifact must have at least one part. The client uses `append: true` and one part of zero bytes.
- The client SHOULD send the report before it sets `lastChunk` on the artifact. If it cannot, it puts the report on the first update of its next audio artifact.
- If the client discards audio of more than one artifact, the list has one report for each of them. An artifact that did not start gets `none`.
- The client MUST NOT send `partial` if it does not know the position. It sends `unknown`.
- The client SHOULD send `complete` for each agent audio artifact that it played to the end since its last report, on the update that opens its next audio artifact. Without it, the agent cannot tell a reply that was heard in full from one it has no information about.
- A later report for the same `artifactId` replaces the earlier one.

The report is in the metadata of the update, not in the stored artifact. Thus a later `Task` snapshot does not show it.

### 2.4 What the agent does with it

- A report with `partial` or `none` tells the agent that the listener spoke before the reply ended. The agent SHOULD treat the content of the artifact after `playedMs` as not given to the listener when it interprets the input that follows.
- The agent MUST NOT read a missing report as `complete`. A missing report has the same meaning as `unknown`.
- A report does not cancel the task and does not change the task state.
- The agent decides how it maps `playedMs` to a position in its text. This extension does not define that mapping.

### 2.5 Not covered in this version

- What the agent does with the remainder of a reply after a report, and what the client does with chunks of that reply that arrive later. This belongs to the section on interruption.
- A report when there is no audio of the listener, for example when the device stops playback. This case needs a different carrier.
- Audio that is sent on a separate media channel. There is no artifact, so `playedMs` has no start point.
- An agent that writes one continuous artifact for all of its audio. The report needs one artifact for each reply.
