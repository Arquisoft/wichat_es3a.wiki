# Trunk-Based Development  
Use of the Trunk-Based Development branching model.  

## Status  
Approved  

## Context  
A protection of the main branch (master) was required to prevent direct commits and to have stricter branch control, as well as a way to manage releases.  

### Alternatives  
* TBD  
* Direct Pull Request to master  

## Decision  
The decision was made to use Trunk-Based Development since it met all the required needs. All branches originate from the develop branch, and once the sprint is completed, it is merged into master to prepare the release, thus protecting the main branch from errors.  

## Consequences  
This approach is expected to keep the master branch clean and facilitate releases while preventing direct commits.  
