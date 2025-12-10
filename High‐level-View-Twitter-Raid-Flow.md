```mermaid
sequenceDiagram
    autonumber
    participant TM as Task Master (Cron, DB, TM API)
    participant Twitter as Twitter API
    participant TG as Raid TG
    
note over TM, Twitter: PHASE 1: Finding Targets (Cost: Low)
loop Every 24 Hours
    TM->>Twitter: GET /2/tweets/search/recent (Query: "(from:<whitelist>[]) Quantum")
    Twitter-->>TM: Returns up to 100 relevant tweets
    TM->>TM: Store to DB as "Relevant Tweets"
end

note over TM, TM: PHASE 2: Load relevant tweets to current active raid (Cost: Zero)
loop Every 6 Hours
    TM->>TM: Check if there is an active raid
    alt Active raid found?
        TM->>TM: Fetch "Relevant Tweets" from DB
        TM->>TM: Load "Relevant Tweets" as quests of active raid
    else No active raid
        TM->>TM: End process early
    end
end

note over TM, TG: PHASE 3: Forward raid quests to raid TG (Cost: Zero)
loop Every 6 Hours
    TM->>TM: Check if there is an active raid quest
    alt Active raid found?
        TM->>TM: Check if there is unforwarded quests 
        alt Unforwarded quests found?
            TM->>TM: Fetch unforwareded quests from DB of active raid
            TM->>TG: Forward found quests to raid telegram group
            TM->>TM: Mark quests as forwarded
        else No unforwarded quests
            TM->>TM: End process early
        end
    else No active raid
        TM->>TM: End process early
    end
end

note over TM, Twitter: PHASE 4: Update active raid leaderboard (Cost: High)
loop Every 24 Hours
    TM->>TM: Check if there is an active raid quest
    alt Active raid found?
        loop Until no more tweets to query
            TM->>Twitter: Query replies from active raid quests with  (relevant tweets)
            Twitter->>TM: Returns up to 100 relevant tweets
            TM->>TM: Store to DB as "Leaderboard Entries"
            alt Has more to query?
                TM->>TM: Delay 15 sec to avoid 60req/15 mins API limit
            else No more to query
                TM->>TM: End 
            end
        end
    else No active raid
        TM->>TM: End process early
    end
end
```