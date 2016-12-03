# Open questions

## Finding users vs. finding users
How do we make it easier to find other users you want to add to your team without exposing sensitive information? We would like to balance "I can find the people I'm looking for" with "cops can figure out who else is on this buoy".

The threat model would be:
1. you are a buoy user with several teams
2. the cops confiscate your phone and can now browse through everything that buoy exposes

## Shared teams

* Should everyone be able to share any team?
* Should all shared teams show on everyone's shared teams section?
* Should there be an additional step to "claim" a shared team as one you care to broadcast to? (maybe this is YAGNI because people can set a "default team")
* Probably only the team owner should be able to see the membership since this could be a large team (for instance, everyone).

## Reducing obligatory setup steps

Right now we have a lot of hoops that you have to jump through just to get started. We need to map out some common cases and count how many hoops the user has to jump through.

Shared teams can reduce that by a lot because in theory if some administrator (or other user) has made a shared team that you want to broadcast to, then all you need to do is mark it as your default and you're done with team setup unless someone wants to add you to a team.

# User types
Buoy Owner, Team Owner, Team Member, Site User

# User stories
## Joining a team
As an existing site user I can accept an invitation and join a team

As a new user I can accept an invitation to join the site and a team. 
> We need to figure out what controls the Buoy Owner has to ‘accept’ new site users or how that is handled. -Andy

## Creating a team

### Shared teams (TBD)

> I think the creation process might be the same, with an option to make the team shared? - Kelly

### Personal Teams

As a User I can create a Personal Team

* Team name
* Invite new site users (email sent out)
* Invite existing site users (based on nickname search/dropdown, email sent out with Team name, owner name, message from owner?)
* Set up optional email SMS link

## Managing teams
### Teams I own

As a Team Owner I can delete a team that I have created

• Send email alerting members of deletion?
> Kind of want to send as few emails as possible? -Kelly

As a Team Owner I can edit the name of a team.

As a Team Owner I can see all invited and confirmed members of a team

As a Team Owner I can remove members of a team

As a Team Owner I can invite new members to a team (Same flow as in ‘Create new team’)

### Teams I belong to

As a Team Member I can see the teams I belong to (by name) and who owns them

As a Team Member I can choose to leave a team
> Send email alerting Team Owner? -Andy
> I think not. -Kelly