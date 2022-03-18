## Design


![Capture1111](https://user-images.githubusercontent.com/43175862/103783917-526e2f00-505f-11eb-97a7-f31b43edf90f.JPG)

### Discussion

#### Why Use Webhooks Instead of Polling an API?
- Webhooks are far more efficient than polling, from a resource and communication standpoint
- **Webhooks are superior to polling in terms of freshness of data, the efficiency of communication, and infrastructure costs.**

We recommend against the use of polling due to HTTP traffic and server load concerns. Let's say you set up a job running every minute that polls an API, This job runs 24 hours a day, 365 days a year. That’s over 500,000 queries per year to the service when in reality there are probably only 20 to 30 calls per day or most of the calls are in one particular month only.

![image](https://user-images.githubusercontent.com/43175862/107006410-18579080-67b7-11eb-9bbc-2d9080baa6d1.png)

We used Firebase as Database :
Firebase is categorized as a NoSQL database program, which stores data in JSON-like documents.
Ngrok is a cross-platform application that exposes local server ports to the Internet