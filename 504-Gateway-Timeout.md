```mermaid
sequenceDiagram
  participant Frontend
  participant Load Balancer
  participant Backend
  Frontend ->> Load Balancer: Click to trigger API call;
  Load Balancer ->> Backend: Redirect Request;
  Load Balancer --> Backend: Slow Response;
  Load Balancer ->> Load Balancer: Timeout;
  Load Balancer ->> Frontend: 504 Gateway Timeout;
```