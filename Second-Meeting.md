# Minutes of the second meeting

## Site and scheduling plan discussion

### Initial proposal
- **LCX Proposal **: Where to borrow, Where to pay
- **CN Proposal **: Balanced number of vehicles at the end of each day (consistent number of stations)

### Finalize the scheme

#### site display mode
1. ** List form **
- Displays multiple sites
- Click the button to display the pop-up window
- Displays the vehicle ID
- Support reservation function

2. ** Map form **
- Site location displayed on the map
- Click to display the vehicle information in the station
- Where you borrow, where you pay
- Loan and return must be completed at the same site

#### Reservation system
- Advance booking requires specific vehicle lock
- Charge based on lock time
- Select a specific time period when booking

## Technology selection
- Front-end framework proposal: Element UI

## Next work arrangement
1. ** Function list refinement **
- Responsible person: Chen Nuo

2. ** Database design **
- Responsible person: Ouyang Linan

## Problem to be confirmed (ask ZHY)
1. Confirm the domain name requirement
2. Confirm the multi-site deployment
3. Reservation System details:
- Whether strict locking is required to book the vehicle
- Handle conflicts between booking time and actual usage
- Handle the impact of timeout on the next subscriber
4. Site loan and return rules:
- Whether to force the same site to borrow and return
- How do I handle reservation conflicts caused by cross-site return

## Next meeting
- Date: February 3