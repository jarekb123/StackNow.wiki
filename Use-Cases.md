> TODO: Move 'Go To Details' logic to domain layer
>
> https://trello.com/c/bQ5VN0aa/23-move-go-to-details-logic-to-domain-layer
# Use cases diagram
![Use cases diagram](https://raw.githubusercontent.com/jarekb123/StackNow/develop/wiki/UseCases.png)
## Find Questions Use Case
### Main scenario
1. User clicks search and provides search query.
2. The app finds questions using provided query and displays found questions on the results list.

### Robustness analysis
![Find questions use case](https://raw.githubusercontent.com/jarekb123/StackNow/develop/wiki/FindQuestionsRobustness.png)

## Show Notification Use Case
### Scenarios
**Main Scenario**
1. Steps 1-2. from Find Questions Main Scenario
2. The app starts finding questions on every predefined time. (eg. on every 15 minutes)  

## Go To Details Use Case

### Scenarios
**Preconditions**
* The app is showing the non-empty search result list.

**Main Scenario**
1. User chooses item from search result list.
2. The app shows screen using chosen item's details URL. 

### Robustness analysis
![GoToDetails robustness](https://raw.githubusercontent.com/jarekb123/StackNow/develop/wiki/GoToDetails.png)

