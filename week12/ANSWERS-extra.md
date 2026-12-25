# Week 12 Extra Practice: Answers

## 1. Why 202 Accepted and not 201 Created?

202 promises that the server received the job and will work on it, but it is not finished yet. If the request waited until printing ended, the user would wait a long time (20 pages take 16 seconds), and a proxy might cut the request. The user could then send the job again and print it twice.

## 2. Why load the list after the stream opens? Why compare versions?

If the page loaded the list first, any change made before the stream opened would be missed. Opening the stream first means no change is lost. The list and the stream use different connections, so an old copy can arrive after a new one. Comparing `version` stops old data from replacing new data.

## 3. Why are SSE enough? When would you use WebSockets?

Only the server has news to send, and the browser only listens. SSE is simple, uses normal HTTP, and reconnects by itself. I would switch to WebSockets if both sides had to send messages often, for example a live chat with typing indicators.

## 4. Why exponential backoff?

A problem often needs time to be fixed, so retrying at once will probably fail again. If a mail server is down and 200 jobs retry immediately, they flood it and make recovery harder. Waiting longer each time (1 s, 2 s, 4 s) reduces the load. Adding a small random delay (jitter) also stops them retrying all at the same moment.

## 5. The API restarts while 3 jobs are waiting. What happens?

The 3 jobs are lost, because they are only in memory. A real queue such as BullMQ with Redis stores jobs outside the API, so they survive a restart (if Redis keeps its data) and a worker can continue them. It also provides retries, backoff and multiple workers.
