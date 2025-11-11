# Cal.com API Endpoints Documentation

> **Note**: This documentation excludes all appstore-related features and endpoints.

## Table of Contents

1. [tRPC API Endpoints](#trpc-api-endpoints)
2. [REST API v1 Endpoints](#rest-api-v1-endpoints)
3. [App Router API Endpoints](#app-router-api-endpoints)

---

## tRPC API Endpoints

**Main Router Location**: `packages/trpc/server/routers/viewer/_router.tsx`

All tRPC endpoints are accessed via POST requests to `/api/trpc/[procedure]` and organized into namespaced routers.

### viewer.apps - App Integration Management
**Router File**: `packages/trpc/server/routers/viewer/apps/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.apps.appById` | query | Get app by ID | `packages/trpc/server/routers/viewer/apps/appById.handler.ts` |
| `viewer.apps.appCredentialsByType` | query | Get app credentials by type | `packages/trpc/server/routers/viewer/apps/appCredentialsByType.handler.ts` |
| `viewer.apps.getUsersDefaultConferencingApp` | query | Get user's default conferencing app | `packages/trpc/server/routers/viewer/apps/getUsersDefaultConferencingApp.handler.ts` |
| `viewer.apps.integrations` | query | List available integrations | `packages/trpc/server/routers/viewer/apps/integrations.handler.ts` |
| `viewer.apps.listLocal` | query (admin) | List local apps | `packages/trpc/server/routers/viewer/apps/listLocal.handler.ts` |
| `viewer.apps.locationOptions` | query | Get location options for apps | `packages/trpc/server/routers/viewer/apps/locationOptions.handler.ts` |
| `viewer.apps.toggle` | mutation (admin) | Toggle app on/off | `packages/trpc/server/routers/viewer/apps/toggle.handler.ts` |
| `viewer.apps.saveKeys` | mutation (admin) | Save app API keys | `packages/trpc/server/routers/viewer/apps/saveKeys.handler.ts` |
| `viewer.apps.checkForGCal` | query | Check for Google Calendar connection | `packages/trpc/server/routers/viewer/apps/checkForGCal.handler.ts` |
| `viewer.apps.setDefaultConferencingApp` | mutation | Set default conferencing app | `packages/trpc/server/routers/viewer/apps/setDefaultConferencingApp.handler.ts` |
| `viewer.apps.updateAppCredentials` | mutation | Update app credentials | `packages/trpc/server/routers/viewer/apps/updateAppCredentials.handler.ts` |
| `viewer.apps.queryForDependencies` | query | Query app dependencies | `packages/trpc/server/routers/viewer/apps/queryForDependencies.handler.ts` |
| `viewer.apps.checkGlobalKeys` | query | Check global keys | `packages/trpc/server/routers/viewer/apps/checkGlobalKeys.handler.ts` |
| `viewer.apps.updateUserDefaultConferencingApp` | mutation | Update user's default conferencing app | `packages/trpc/server/routers/viewer/apps/updateUserDefaultConferencingApp.handler.ts` |

### viewer.me - Current User Profile
**Router File**: `packages/trpc/server/routers/viewer/me/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.me.bookingUnconfirmedCount` | query | Get count of unconfirmed bookings | `packages/trpc/server/routers/viewer/me/bookingUnconfirmedCount.handler.ts` |
| `viewer.me.deleteMe` | mutation | Delete user account with password | `packages/trpc/server/routers/viewer/me/deleteMe.handler.ts` |
| `viewer.me.deleteMeWithoutPassword` | mutation | Delete user account without password | `packages/trpc/server/routers/viewer/me/deleteMeWithoutPassword.handler.ts` |
| `viewer.me.get` | query | Get current user profile | `packages/trpc/server/routers/viewer/me/get.handler.ts` |
| `viewer.me.getUserTimePreferences` | query | Get user time preferences | `packages/trpc/server/routers/viewer/me/getUserTimePreferences.handler.ts` |
| `viewer.me.getUserTopBanners` | query | Get user top banners | `packages/trpc/server/routers/viewer/me/getUserTopBanners.handler.ts` |
| `viewer.me.myStats` | query | Get user statistics | `packages/trpc/server/routers/viewer/me/myStats.handler.ts` |
| `viewer.me.platformMe` | query | Get platform user info | `packages/trpc/server/routers/viewer/me/platformMe.handler.ts` |
| `viewer.me.shouldVerifyEmail` | query | Check if email verification is needed | `packages/trpc/server/routers/viewer/me/shouldVerifyEmail.handler.ts` |
| `viewer.me.updateProfile` | mutation | Update user profile | `packages/trpc/server/routers/viewer/me/updateProfile.handler.ts` |

### viewer.auth - Authentication
**Router File**: `packages/trpc/server/routers/viewer/auth/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.auth.changePassword` | mutation | Change user password | `packages/trpc/server/routers/viewer/auth/changePassword.handler.ts` |
| `viewer.auth.verifyPassword` | mutation | Verify user password | `packages/trpc/server/routers/viewer/auth/verifyPassword.handler.ts` |
| `viewer.auth.verifyCodeUnAuthenticated` | mutation (public) | Verify code without auth | `packages/trpc/server/routers/viewer/auth/verifyCodeUnAuthenticated.handler.ts` |
| `viewer.auth.sendVerifyEmailCode` | mutation (public) | Send email verification code | `packages/trpc/server/routers/viewer/auth/sendVerifyEmailCode.handler.ts` |
| `viewer.auth.resendVerifyEmail` | mutation | Resend verification email | `packages/trpc/server/routers/viewer/auth/resendVerifyEmail.handler.ts` |
| `viewer.auth.createAccountPassword` | mutation | Create account password | `packages/trpc/server/routers/viewer/auth/createAccountPassword.handler.ts` |

### viewer.bookings - Booking Management
**Router File**: `packages/trpc/server/routers/viewer/bookings/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.bookings.get` | query | Get booking details | `packages/trpc/server/routers/viewer/bookings/get.handler.ts` |
| `viewer.bookings.requestReschedule` | mutation | Request booking reschedule | `packages/trpc/server/routers/viewer/bookings/requestReschedule.handler.ts` |
| `viewer.bookings.editLocation` | mutation | Edit booking location | `packages/trpc/server/routers/viewer/bookings/editLocation.handler.ts` |
| `viewer.bookings.addGuests` | mutation | Add guests to booking | `packages/trpc/server/routers/viewer/bookings/addGuests.handler.ts` |
| `viewer.bookings.confirm` | mutation | Confirm booking | `packages/trpc/server/routers/viewer/bookings/confirm.handler.ts` |
| `viewer.bookings.getBookingAttendees` | query | Get booking attendees | `packages/trpc/server/routers/viewer/bookings/getBookingAttendees.handler.ts` |
| `viewer.bookings.find` | query (public) | Find booking | `packages/trpc/server/routers/viewer/bookings/find.handler.ts` |
| `viewer.bookings.getInstantBookingLocation` | query (public) | Get instant booking location | `packages/trpc/server/routers/viewer/bookings/getInstantBookingLocation.handler.ts` |

### viewer.calendars - Calendar Integration
**Router File**: `packages/trpc/server/routers/viewer/calendars.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.calendars.connectedCalendars` | query | Get connected calendars | `packages/trpc/server/routers/viewer/connectedCalendars.handler.ts` |
| `viewer.calendars.setDestinationCalendar` | mutation | Set destination calendar | `packages/trpc/server/routers/viewer/setDestinationCalendar.handler.ts` |

### viewer.credentials - Credential Management
**Router File**: `packages/trpc/server/routers/viewer/credentials.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.credentials.delete` | mutation | Delete credential | `packages/trpc/server/routers/viewer/deleteCredential.handler.ts` |

### viewer.eventTypes - Event Type Management
**Router File**: `packages/trpc/server/routers/viewer/eventTypes/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.eventTypes.getByViewer` | query | Get event types for viewer | `packages/trpc/server/routers/viewer/eventTypes/getByViewer.handler.ts` |
| `viewer.eventTypes.getUserEventGroups` | query | Get user event groups | `packages/trpc/server/routers/viewer/eventTypes/getUserEventGroups.handler.ts` |
| `viewer.eventTypes.getEventTypesFromGroup` | query | Get event types from group | `packages/trpc/server/routers/viewer/eventTypes/getEventTypesFromGroup.handler.ts` |
| `viewer.eventTypes.getTeamAndEventTypeOptions` | query | Get team and event type options | `packages/trpc/server/routers/viewer/eventTypes/getTeamAndEventTypeOptions.handler.ts` |
| `viewer.eventTypes.list` | query | List event types | `packages/trpc/server/routers/viewer/eventTypes/list.handler.ts` |
| `viewer.eventTypes.listWithTeam` | query | List event types with team info | `packages/trpc/server/routers/viewer/eventTypes/listWithTeam.handler.ts` |
| `viewer.eventTypes.create` | mutation | Create event type | `packages/trpc/server/routers/viewer/eventTypes/create.handler.ts` |
| `viewer.eventTypes.get` | query | Get event type by ID | `packages/trpc/server/routers/viewer/eventTypes/get.handler.ts` |
| `viewer.eventTypes.update` | mutation | Update event type | `packages/trpc/server/routers/viewer/eventTypes/update.handler.ts` |
| `viewer.eventTypes.delete` | mutation | Delete event type | `packages/trpc/server/routers/viewer/eventTypes/delete.handler.ts` |
| `viewer.eventTypes.duplicate` | mutation | Duplicate event type | `packages/trpc/server/routers/viewer/eventTypes/duplicate.handler.ts` |
| `viewer.eventTypes.bulkEventFetch` | query | Bulk fetch events | `packages/trpc/server/routers/viewer/eventTypes/bulkEventFetch.handler.ts` |
| `viewer.eventTypes.bulkUpdateToDefaultLocation` | mutation | Bulk update to default location | `packages/trpc/server/routers/viewer/eventTypes/bulkUpdateToDefaultLocation.handler.ts` |

### viewer.availability - Availability Management
**Router File**: `packages/trpc/server/routers/viewer/availability/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.availability.list` | query | List availability schedules | `packages/trpc/server/routers/viewer/availability/list.handler.ts` |
| `viewer.availability.user` | query | Get user availability | `packages/trpc/server/routers/viewer/availability/user.handler.ts` |
| `viewer.availability.listTeam` | query | List team availability | `packages/trpc/server/routers/viewer/availability/listTeam.handler.ts` |
| `viewer.availability.calendarOverlay` | query | Get calendar overlay | `packages/trpc/server/routers/viewer/availability/calendarOverlay.handler.ts` |
| `viewer.availability.schedule.get` | query | Get schedule by ID | `packages/trpc/server/routers/viewer/availability/schedule/get.handler.ts` |
| `viewer.availability.schedule.create` | mutation | Create schedule | `packages/trpc/server/routers/viewer/availability/schedule/create.handler.ts` |
| `viewer.availability.schedule.delete` | mutation | Delete schedule | `packages/trpc/server/routers/viewer/availability/schedule/delete.handler.ts` |
| `viewer.availability.schedule.update` | mutation | Update schedule | `packages/trpc/server/routers/viewer/availability/schedule/update.handler.ts` |
| `viewer.availability.schedule.duplicate` | mutation | Duplicate schedule | `packages/trpc/server/routers/viewer/availability/schedule/duplicate.handler.ts` |
| `viewer.availability.schedule.getScheduleByUserId` | query | Get schedule by user ID | `packages/trpc/server/routers/viewer/availability/schedule/getScheduleByUserId.handler.ts` |
| `viewer.availability.schedule.getAllSchedulesByUserId` | query | Get all schedules by user ID | `packages/trpc/server/routers/viewer/availability/schedule/getAllSchedulesByUserId.handler.ts` |
| `viewer.availability.schedule.getScheduleByEventSlug` | query | Get schedule by event slug | `packages/trpc/server/routers/viewer/availability/schedule/getScheduleByEventSlug.handler.ts` |
| `viewer.availability.schedule.bulkUpdateToDefaultAvailability` | mutation | Bulk update to default availability | `packages/trpc/server/routers/viewer/availability/schedule/bulkUpdateToDefaultAvailability.handler.ts` |

### viewer.teams - Team Management
**Router File**: `packages/trpc/server/routers/viewer/teams/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.teams.get` | query | Get team by ID | `packages/trpc/server/routers/viewer/teams/get.handler.ts` |
| `viewer.teams.list` | query | List teams user is member of | `packages/trpc/server/routers/viewer/teams/list.handler.ts` |
| `viewer.teams.listOwnedTeams` | query | List teams user owns/admins | `packages/trpc/server/routers/viewer/teams/listOwnedTeams.handler.ts` |
| `viewer.teams.create` | mutation | Create team | `packages/trpc/server/routers/viewer/teams/create.handler.ts` |
| `viewer.teams.update` | mutation | Update team | `packages/trpc/server/routers/viewer/teams/update.handler.ts` |
| `viewer.teams.delete` | mutation | Delete team | `packages/trpc/server/routers/viewer/teams/delete.handler.ts` |
| `viewer.teams.removeMember` | mutation | Remove team member | `packages/trpc/server/routers/viewer/teams/removeMember.handler.ts` |
| `viewer.teams.inviteMember` | mutation | Invite team member | `packages/trpc/server/routers/viewer/teams/inviteMember/inviteMember.handler.ts` |
| `viewer.teams.acceptOrLeave` | mutation | Accept or leave team | `packages/trpc/server/routers/viewer/teams/acceptOrLeave.handler.ts` |
| `viewer.teams.changeMemberRole` | mutation | Change member role | `packages/trpc/server/routers/viewer/teams/changeMemberRole.handler.ts` |
| `viewer.teams.getMemberAvailability` | query | Get member availability | `packages/trpc/server/routers/viewer/teams/getMemberAvailability.handler.ts` |
| `viewer.teams.getMembershipbyUser` | query | Get membership by user | `packages/trpc/server/routers/viewer/teams/getMembershipbyUser.handler.ts` |
| `viewer.teams.updateMembership` | mutation | Update membership | `packages/trpc/server/routers/viewer/teams/updateMembership.handler.ts` |
| `viewer.teams.publish` | mutation | Publish team | `packages/trpc/server/routers/viewer/teams/publish.handler.ts` |
| `viewer.teams.getUpgradeable` | query | Get upgradeable teams | `packages/trpc/server/routers/viewer/teams/getUpgradeable.handler.ts` |
| `viewer.teams.listMembers` | query | List team members | `packages/trpc/server/routers/viewer/teams/listMembers.handler.ts` |
| `viewer.teams.listSimpleMembers` | query | List simple team members | `packages/trpc/server/routers/viewer/teams/listSimpleMembers.handler.ts` |
| `viewer.teams.legacyListMembers` | query | Legacy list members | `packages/trpc/server/routers/viewer/teams/legacyListMembers.handler.ts` |
| `viewer.teams.getUserConnectedApps` | query | Get user connected apps | `packages/trpc/server/routers/viewer/teams/getUserConnectedApps.handler.ts` |
| `viewer.teams.hasTeamPlan` | query | Check if team has plan | `packages/trpc/server/routers/viewer/teams/hasTeamPlan.handler.ts` |
| `viewer.teams.listInvites` | query | List team invites | `packages/trpc/server/routers/viewer/teams/listInvites.handler.ts` |
| `viewer.teams.createInvite` | mutation | Create invite | `packages/trpc/server/routers/viewer/teams/createInvite.handler.ts` |
| `viewer.teams.setInviteExpiration` | mutation | Set invite expiration | `packages/trpc/server/routers/viewer/teams/setInviteExpiration.handler.ts` |
| `viewer.teams.deleteInvite` | mutation | Delete invite | `packages/trpc/server/routers/viewer/teams/deleteInvite.handler.ts` |
| `viewer.teams.inviteMemberByToken` | mutation | Invite member by token | `packages/trpc/server/routers/viewer/teams/inviteMemberByToken.handler.ts` |
| `viewer.teams.hasEditPermissionForUser` | query | Check edit permission | `packages/trpc/server/routers/viewer/teams/hasEditPermissionForUser.handler.ts` |
| `viewer.teams.resendInvitation` | mutation | Resend invitation | `packages/trpc/server/routers/viewer/teams/resendInvitation.handler.ts` |
| `viewer.teams.roundRobinReassign` | mutation | Round robin reassign | `packages/trpc/server/routers/viewer/teams/roundRobinReassign.handler.ts` |
| `viewer.teams.roundRobinManualReassign` | mutation | Manual round robin reassign | `packages/trpc/server/routers/viewer/teams/roundRobinManualReassign.handler.ts` |
| `viewer.teams.getRoundRobinHostsToReassign` | query | Get round robin hosts to reassign | `packages/trpc/server/routers/viewer/teams/getRoundRobinHostsToReassign.handler.ts` |
| `viewer.teams.checkIfMembershipExists` | mutation | Check if membership exists | `packages/trpc/server/routers/viewer/teams/checkIfMembershipExists.handler.ts` |
| `viewer.teams.addMembersToEventTypes` | mutation | Add members to event types | `packages/trpc/server/routers/viewer/teams/addMembersToEventTypes.handler.ts` |
| `viewer.teams.removeHostsFromEventTypes` | mutation | Remove hosts from event types | `packages/trpc/server/routers/viewer/teams/removeHostsFromEventTypes.handler.ts` |
| `viewer.teams.getInternalNotesPresets` | query | Get internal notes presets | `packages/trpc/server/routers/viewer/teams/getInternalNotesPresets.handler.ts` |
| `viewer.teams.updateInternalNotesPresets` | mutation | Update internal notes presets | `packages/trpc/server/routers/viewer/teams/updateInternalNotesPresets.handler.ts` |
| `viewer.teams.hasActiveTeamPlan` | query | Check if team has active plan | `packages/trpc/server/routers/viewer/teams/hasActiveTeamPlan.handler.ts` |
| `viewer.teams.skipTeamTrials` | mutation | Skip team trials | `packages/trpc/server/routers/viewer/teams/skipTeamTrials.handler.ts` |

### viewer.webhook - Webhook Management
**Router File**: `packages/trpc/server/routers/viewer/webhook/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.webhook.list` | query | List webhooks | `packages/trpc/server/routers/viewer/webhook/list.handler.ts` |
| `viewer.webhook.get` | query | Get webhook by ID | `packages/trpc/server/routers/viewer/webhook/get.handler.ts` |
| `viewer.webhook.create` | mutation | Create webhook | `packages/trpc/server/routers/viewer/webhook/create.handler.ts` |
| `viewer.webhook.edit` | mutation | Edit webhook | `packages/trpc/server/routers/viewer/webhook/edit.handler.ts` |
| `viewer.webhook.delete` | mutation | Delete webhook | `packages/trpc/server/routers/viewer/webhook/delete.handler.ts` |
| `viewer.webhook.testTrigger` | mutation | Test webhook trigger | `packages/trpc/server/routers/viewer/webhook/testTrigger.handler.ts` |
| `viewer.webhook.getByViewer` | query | Get webhooks by viewer | `packages/trpc/server/routers/viewer/webhook/getByViewer.handler.ts` |

### viewer.apiKeys - API Key Management
**Router File**: `packages/trpc/server/routers/viewer/apiKeys/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.apiKeys.list` | query | List API keys | `packages/trpc/server/routers/viewer/apiKeys/list.handler.ts` |
| `viewer.apiKeys.findKeyOfType` | query | Find key of type | `packages/trpc/server/routers/viewer/apiKeys/findKeyOfType.handler.ts` |
| `viewer.apiKeys.create` | mutation | Create API key | `packages/trpc/server/routers/viewer/apiKeys/create.handler.ts` |
| `viewer.apiKeys.edit` | mutation | Edit API key | `packages/trpc/server/routers/viewer/apiKeys/edit.handler.ts` |
| `viewer.apiKeys.delete` | mutation | Delete API key | `packages/trpc/server/routers/viewer/apiKeys/delete.handler.ts` |

### viewer.slots - Slot/Availability Checking
**Router File**: `packages/trpc/server/routers/viewer/slots/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.slots.getSchedule` | query (public) | Get available schedule slots | `packages/trpc/server/routers/viewer/slots/getSchedule.handler.ts` |
| `viewer.slots.reserveSlot` | mutation (public) | Reserve a time slot | `packages/trpc/server/routers/viewer/slots/reserveSlot.handler.ts` |
| `viewer.slots.isAvailable` | query (public) | Check if slot is available | `packages/trpc/server/routers/viewer/slots/isAvailable.handler.ts` |
| `viewer.slots.removeSelectedSlotMark` | mutation (public) | Remove selected slot mark | `packages/trpc/server/routers/viewer/slots/removeSelectedSlotMark.handler.ts` |

### viewer.workflows - Workflow Automation
**Router File**: `packages/trpc/server/routers/viewer/workflows/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.workflows.list` | query | List workflows | `packages/trpc/server/routers/viewer/workflows/list.handler.ts` |
| `viewer.workflows.get` | query | Get workflow by ID | `packages/trpc/server/routers/viewer/workflows/get.handler.ts` |
| `viewer.workflows.create` | mutation | Create workflow | `packages/trpc/server/routers/viewer/workflows/create.handler.ts` |
| `viewer.workflows.delete` | mutation | Delete workflow | `packages/trpc/server/routers/viewer/workflows/delete.handler.ts` |
| `viewer.workflows.update` | mutation | Update workflow | `packages/trpc/server/routers/viewer/workflows/update.handler.ts` |
| `viewer.workflows.activateEventType` | mutation | Activate workflow for event type | `packages/trpc/server/routers/viewer/workflows/activateEventType.handler.ts` |
| `viewer.workflows.sendVerificationCode` | mutation | Send verification code | `packages/trpc/server/routers/viewer/workflows/sendVerificationCode.handler.ts` |
| `viewer.workflows.verifyPhoneNumber` | mutation | Verify phone number | `packages/trpc/server/routers/viewer/workflows/verifyPhoneNumber.handler.ts` |
| `viewer.workflows.getVerifiedNumbers` | query | Get verified numbers | `packages/trpc/server/routers/viewer/workflows/getVerifiedNumbers.handler.ts` |
| `viewer.workflows.getVerifiedEmails` | query | Get verified emails | `packages/trpc/server/routers/viewer/workflows/getVerifiedEmails.handler.ts` |
| `viewer.workflows.verifyEmailCode` | mutation | Verify email code | `packages/trpc/server/routers/viewer/workflows/verifyEmailCode.handler.ts` |
| `viewer.workflows.getWorkflowActionOptions` | query | Get workflow action options | `packages/trpc/server/routers/viewer/workflows/getWorkflowActionOptions.handler.ts` |
| `viewer.workflows.filteredList` | query | Get filtered workflow list | `packages/trpc/server/routers/viewer/workflows/filteredList.handler.ts` |
| `viewer.workflows.getAllActiveWorkflows` | query | Get all active workflows | `packages/trpc/server/routers/viewer/workflows/getAllActiveWorkflows.handler.ts` |
| `viewer.workflows.workflowOrder` | mutation | Update workflow order | `packages/trpc/server/routers/viewer/workflows/workflowOrder.handler.ts` |

### viewer.saml - SAML SSO
**Router File**: `packages/trpc/server/routers/viewer/saml/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.saml.get` | query | Get SAML connection | `packages/trpc/server/routers/viewer/saml/get.handler.ts` |
| `viewer.saml.update` | mutation | Update SAML connection | `packages/trpc/server/routers/viewer/saml/update.handler.ts` |
| `viewer.saml.delete` | mutation | Delete SAML connection | `packages/trpc/server/routers/viewer/saml/delete.handler.ts` |
| `viewer.saml.updateOIDC` | mutation | Update OIDC connection | `packages/trpc/server/routers/viewer/saml/updateOIDC.handler.ts` |

### viewer.organizations - Organization Management
**Router File**: `packages/trpc/server/routers/viewer/organizations/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.organizations.getOrganizationOnboarding` | query | Get org onboarding status | `packages/trpc/server/routers/viewer/organizations/getOrganizationOnboarding.handler.ts` |
| `viewer.organizations.create` | mutation | Create organization | `packages/trpc/server/routers/viewer/organizations/create.handler.ts` |
| `viewer.organizations.intentToCreateOrg` | mutation | Intent to create org | `packages/trpc/server/routers/viewer/organizations/intentToCreateOrg.handler.ts` |
| `viewer.organizations.createWithPaymentIntent` | mutation | Create org with payment | `packages/trpc/server/routers/viewer/organizations/createWithPaymentIntent.handler.ts` |
| `viewer.organizations.update` | mutation | Update organization | `packages/trpc/server/routers/viewer/organizations/update.handler.ts` |
| `viewer.organizations.verifyCode` | mutation | Verify org code | `packages/trpc/server/routers/viewer/organizations/verifyCode.handler.ts` |
| `viewer.organizations.createTeams` | mutation | Create teams in org | `packages/trpc/server/routers/viewer/organizations/createTeams.handler.ts` |
| `viewer.organizations.listCurrent` | query | List current orgs | `packages/trpc/server/routers/viewer/organizations/listCurrent.handler.ts` |
| `viewer.organizations.checkIfOrgNeedsUpgrade` | query | Check if org needs upgrade | `packages/trpc/server/routers/viewer/organizations/checkIfOrgNeedsUpgrade.handler.ts` |
| `viewer.organizations.publish` | mutation | Publish organization | `packages/trpc/server/routers/viewer/organizations/publish.handler.ts` |
| `viewer.organizations.setPassword` | mutation | Set org password | `packages/trpc/server/routers/viewer/organizations/setPassword.handler.ts` |
| `viewer.organizations.getMembers` | query | Get org members | `packages/trpc/server/routers/viewer/organizations/getMembers.handler.ts` |
| `viewer.organizations.listMembers` | query | List org members | `packages/trpc/server/routers/viewer/organizations/listMembers.handler.ts` |
| `viewer.organizations.getBrand` | query | Get org brand | `packages/trpc/server/routers/viewer/organizations/getBrand.handler.ts` |
| `viewer.organizations.getUser` | query | Get org user | `packages/trpc/server/routers/viewer/organizations/getUser.handler.ts` |
| `viewer.organizations.updateUser` | mutation | Update org user | `packages/trpc/server/routers/viewer/organizations/updateUser.handler.ts` |
| `viewer.organizations.getTeams` | query | Get org teams | `packages/trpc/server/routers/viewer/organizations/getTeams.handler.ts` |
| `viewer.organizations.addMembersToTeams` | mutation | Add members to teams | `packages/trpc/server/routers/viewer/organizations/addMembersToTeams.handler.ts` |
| `viewer.organizations.addMembersToEventTypes` | mutation | Add members to event types | `packages/trpc/server/routers/viewer/organizations/addMembersToEventTypes.handler.ts` |
| `viewer.organizations.removeHostsFromEventTypes` | mutation | Remove hosts from event types | `packages/trpc/server/routers/viewer/organizations/removeHostsFromEventTypes.handler.ts` |
| `viewer.organizations.bulkDeleteUsers` | mutation | Bulk delete users | `packages/trpc/server/routers/viewer/organizations/bulkDeleteUsers.handler.ts` |
| `viewer.organizations.listOtherTeamMembers` | query (org admin) | List other team members | `packages/trpc/server/routers/viewer/organizations/listOtherTeamMembers.handler.ts` |
| `viewer.organizations.getOtherTeam` | query (org admin) | Get other team | `packages/trpc/server/routers/viewer/organizations/getOtherTeam.handler.ts` |
| `viewer.organizations.listOtherTeams` | query | List other teams | `packages/trpc/server/routers/viewer/organizations/listOtherTeams.handler.ts` |
| `viewer.organizations.deleteTeam` | mutation (org admin) | Delete team | `packages/trpc/server/routers/viewer/organizations/deleteTeam.handler.ts` |
| `viewer.organizations.adminGetAll` | query (admin) | Admin get all orgs | `packages/trpc/server/routers/viewer/organizations/adminGetAll.handler.ts` |
| `viewer.organizations.adminGet` | query (admin) | Admin get org | `packages/trpc/server/routers/viewer/organizations/adminGet.handler.ts` |
| `viewer.organizations.adminUpdate` | mutation (admin) | Admin update org | `packages/trpc/server/routers/viewer/organizations/adminUpdate.handler.ts` |
| `viewer.organizations.adminVerify` | mutation (admin) | Admin verify org | `packages/trpc/server/routers/viewer/organizations/adminVerify.handler.ts` |
| `viewer.organizations.adminDelete` | mutation (admin) | Admin delete org | `packages/trpc/server/routers/viewer/organizations/adminDelete.handler.ts` |
| `viewer.organizations.createPhoneCall` | mutation | Create phone call | `packages/trpc/server/routers/viewer/organizations/createPhoneCall.handler.ts` |
| `viewer.organizations.getFacetedValues` | query | Get faceted values | `packages/trpc/server/routers/viewer/organizations/getFacetedValues.handler.ts` |

### viewer.payments - Payment Processing
**Router File**: `packages/trpc/server/routers/viewer/payments.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.payments.chargeCard` | mutation | Charge payment card | `packages/trpc/server/routers/viewer/payments/chargeCard.handler.ts` |

### viewer.i18n - Internationalization
**Router File**: `packages/trpc/server/routers/viewer/i18n.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.i18n.get` | query (public) | Get translations | `packages/trpc/server/routers/viewer/i18n.handler.ts` |

### viewer.oAuth - OAuth Management
**Router File**: `packages/trpc/server/routers/viewer/oAuth/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.oAuth.getClient` | query | Get OAuth client | `packages/trpc/server/routers/viewer/oAuth/getClient.handler.ts` |
| `viewer.oAuth.addClient` | mutation (admin) | Add OAuth client | `packages/trpc/server/routers/viewer/oAuth/addClient.handler.ts` |
| `viewer.oAuth.generateAuthCode` | mutation | Generate auth code | `packages/trpc/server/routers/viewer/oAuth/generateAuthCode.handler.ts` |

### viewer.dsync - Directory Sync
**Router File**: `packages/trpc/server/routers/viewer/dsync/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.dsync.create` | mutation (org admin) | Create directory sync | `packages/trpc/server/routers/viewer/dsync/create.handler.ts` |
| `viewer.dsync.get` | query (org admin) | Get directory sync | `packages/trpc/server/routers/viewer/dsync/get.handler.ts` |
| `viewer.dsync.delete` | mutation (org admin) | Delete directory sync | `packages/trpc/server/routers/viewer/dsync/delete.handler.ts` |

### viewer.admin - Admin Operations
**Router File**: `packages/trpc/server/routers/viewer/admin/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.admin.listPaginated` | query (admin) | List users paginated | `packages/trpc/server/routers/viewer/admin/listPaginated.handler.ts` |
| `viewer.admin.sendPasswordReset` | mutation (admin) | Send password reset | `packages/trpc/server/routers/viewer/admin/sendPasswordReset.handler.ts` |
| `viewer.admin.lockUserAccount` | mutation (admin) | Lock user account | `packages/trpc/server/routers/viewer/admin/lockUserAccount.handler.ts` |
| `viewer.admin.toggleFeatureFlag` | mutation (admin) | Toggle feature flag | `packages/trpc/server/routers/viewer/admin/toggleFeatureFlag.handler.ts` |
| `viewer.admin.removeTwoFactor` | mutation (admin) | Remove 2FA | `packages/trpc/server/routers/viewer/admin/removeTwoFactor.handler.ts` |
| `viewer.admin.getSMSLockStateTeamsUsers` | query (admin) | Get SMS lock state | `packages/trpc/server/routers/viewer/admin/getSMSLockStateTeamsUsers.handler.ts` |
| `viewer.admin.setSMSLockState` | mutation (admin) | Set SMS lock state | `packages/trpc/server/routers/viewer/admin/setSMSLockState.handler.ts` |
| `viewer.admin.createSelfHostedLicense` | mutation (admin) | Create self-hosted license | `packages/trpc/server/routers/viewer/admin/createSelfHostedLicense.handler.ts` |
| `viewer.admin.verifyWorkflows` | mutation (admin) | Verify workflows | `packages/trpc/server/routers/viewer/admin/verifyWorkflows.handler.ts` |
| `viewer.admin.whitelistUserWorkflows` | mutation (admin) | Whitelist user workflows | `packages/trpc/server/routers/viewer/admin/whitelistUserWorkflows.handler.ts` |
| `viewer.admin.workspacePlatform.list` | query (admin) | List workspace platforms | `packages/trpc/server/routers/viewer/admin/workspacePlatform/list.handler.ts` |
| `viewer.admin.workspacePlatform.add` | mutation (admin) | Add workspace platform | `packages/trpc/server/routers/viewer/admin/workspacePlatform/add.handler.ts` |
| `viewer.admin.workspacePlatform.update` | mutation (admin) | Update workspace platform | `packages/trpc/server/routers/viewer/admin/workspacePlatform/update.handler.ts` |
| `viewer.admin.workspacePlatform.updateServiceAccount` | mutation (admin) | Update service account | `packages/trpc/server/routers/viewer/admin/workspacePlatform/updateServiceAccount.handler.ts` |
| `viewer.admin.workspacePlatform.toggleEnabled` | mutation (admin) | Toggle workspace platform | `packages/trpc/server/routers/viewer/admin/workspacePlatform/toggleEnabled.handler.ts` |

### viewer.attributes - User Attributes
**Router File**: `packages/trpc/server/routers/viewer/attributes/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.attributes.list` | query | List attributes | `packages/trpc/server/routers/viewer/attributes/list.handler.ts` |
| `viewer.attributes.get` | query | Get attribute | `packages/trpc/server/routers/viewer/attributes/get.handler.ts` |
| `viewer.attributes.getByUserId` | query | Get attributes by user ID | `packages/trpc/server/routers/viewer/attributes/getByUserId.handler.ts` |
| `viewer.attributes.create` | mutation (org admin) | Create attribute | `packages/trpc/server/routers/viewer/attributes/create.handler.ts` |
| `viewer.attributes.edit` | mutation (org admin) | Edit attribute | `packages/trpc/server/routers/viewer/attributes/edit.handler.ts` |
| `viewer.attributes.delete` | mutation (org admin) | Delete attribute | `packages/trpc/server/routers/viewer/attributes/delete.handler.ts` |
| `viewer.attributes.toggleActive` | mutation (org admin) | Toggle attribute active | `packages/trpc/server/routers/viewer/attributes/toggleActive.handler.ts` |
| `viewer.attributes.assignUserToAttribute` | mutation (org admin) | Assign user to attribute | `packages/trpc/server/routers/viewer/attributes/assignUserToAttribute.handler.ts` |
| `viewer.attributes.bulkAssignAttributes` | mutation (org admin) | Bulk assign attributes | `packages/trpc/server/routers/viewer/attributes/bulkAssignAttributes.handler.ts` |
| `viewer.attributes.findTeamMembersMatchingAttributeLogic` | query | Find team members matching attribute logic | `packages/trpc/server/routers/viewer/attributes/findTeamMembersMatchingAttributeLogic.handler.ts` |

### viewer.googleWorkspace - Google Workspace Integration
**Router File**: `packages/trpc/server/routers/viewer/googleWorkspace.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.googleWorkspace.checkForGWorkspace` | query | Check for Google Workspace | `packages/trpc/server/routers/viewer/googleWorkspace/checkForGWorkspace.handler.ts` |
| `viewer.googleWorkspace.getUsersFromGWorkspace` | mutation | Get users from Google Workspace | `packages/trpc/server/routers/viewer/googleWorkspace/getUsersFromGWorkspace.handler.ts` |
| `viewer.googleWorkspace.removeCurrentGoogleWorkspaceConnection` | mutation | Remove Google Workspace connection | `packages/trpc/server/routers/viewer/googleWorkspace/removeCurrentGoogleWorkspaceConnection.handler.ts` |

### viewer.calVideo - Cal Video
**Router File**: `packages/trpc/server/routers/viewer/calVideo.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.calVideo.getCalVideoRecordings` | query | Get Cal video recordings | `packages/trpc/server/routers/viewer/calVideo/getCalVideoRecordings.handler.ts` |
| `viewer.calVideo.getDownloadLinkOfCalVideoRecordings` | query | Get download link for recordings | `packages/trpc/server/routers/viewer/calVideo/getDownloadLinkOfCalVideoRecordings.handler.ts` |

### viewer.credits - Credits System
**Router File**: `packages/trpc/server/routers/viewer/credits.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.credits.getAllCredits` | query | Get all credits | `packages/trpc/server/routers/viewer/credits/getAllCredits.handler.ts` |
| `viewer.credits.buyCredits` | mutation | Buy credits | `packages/trpc/server/routers/viewer/credits/buyCredits.handler.ts` |

### viewer.deploymentSetup - Deployment Setup
**Router File**: `packages/trpc/server/routers/viewer/deploymentSetup.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.deploymentSetup.update` | mutation (admin) | Update deployment setup | `packages/trpc/server/routers/viewer/deploymentSetup/update.handler.ts` |

### viewer.filterSegments - Filter Segments
**Router File**: `packages/trpc/server/routers/viewer/filterSegments/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.filterSegments.list` | query | List filter segments | `packages/trpc/server/routers/viewer/filterSegments/list.handler.ts` |
| `viewer.filterSegments.create` | mutation | Create filter segment | `packages/trpc/server/routers/viewer/filterSegments/create.handler.ts` |
| `viewer.filterSegments.update` | mutation | Update filter segment | `packages/trpc/server/routers/viewer/filterSegments/update.handler.ts` |
| `viewer.filterSegments.delete` | mutation | Delete filter segment | `packages/trpc/server/routers/viewer/filterSegments/delete.handler.ts` |

### viewer.highPerf - High Performance Operations
**Router File**: `packages/trpc/server/routers/viewer/highPerf.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.highPerf.getTeamSchedule` | query (public) | Get team schedule (optimized) | `packages/trpc/server/routers/viewer/highPerf/getTeamSchedule.handler.ts` |

### viewer.travelSchedules - Travel Schedules
**Router File**: `packages/trpc/server/routers/viewer/travelSchedules.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.travelSchedules.get` | query | Get travel schedules | `packages/trpc/server/routers/viewer/travelSchedules/get.handler.ts` |

### viewer.delegationCredential - Delegation Credentials
**Router File**: `packages/trpc/server/routers/viewer/delegationCredential/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.delegationCredential.list` | query (org admin) | List delegation credentials | `packages/trpc/server/routers/viewer/delegationCredential/list.handler.ts` |
| `viewer.delegationCredential.update` | mutation (org admin) | Update delegation credential | `packages/trpc/server/routers/viewer/delegationCredential/update.handler.ts` |
| `viewer.delegationCredential.add` | mutation (org admin) | Add delegation credential | `packages/trpc/server/routers/viewer/delegationCredential/add.handler.ts` |
| `viewer.delegationCredential.toggleEnabled` | mutation (org admin) | Toggle delegation credential | `packages/trpc/server/routers/viewer/delegationCredential/toggleEnabled.handler.ts` |
| `viewer.delegationCredential.getAffectedMembersForDisable` | query (org admin) | Get affected members | `packages/trpc/server/routers/viewer/delegationCredential/getAffectedMembersForDisable.handler.ts` |
| `viewer.delegationCredential.delete` | mutation (org admin) | Delete delegation credential | `packages/trpc/server/routers/viewer/delegationCredential/delete.handler.ts` |
| `viewer.delegationCredential.listWorkspacePlatforms` | query | List workspace platforms | `packages/trpc/server/routers/viewer/delegationCredential/listWorkspacePlatforms.handler.ts` |

### viewer.ooo - Out of Office
**Router File**: `packages/trpc/server/routers/viewer/ooo/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `viewer.ooo.outOfOfficeCreateOrUpdate` | mutation | Create or update OOO entry | `packages/trpc/server/routers/viewer/ooo/outOfOfficeCreateOrUpdate.handler.ts` |
| `viewer.ooo.outOfOfficeEntryDelete` | mutation | Delete OOO entry | `packages/trpc/server/routers/viewer/ooo/outOfOfficeEntryDelete.handler.ts` |
| `viewer.ooo.outOfOfficeEntriesList` | query | List OOO entries | `packages/trpc/server/routers/viewer/ooo/outOfOfficeEntriesList.handler.ts` |
| `viewer.ooo.outOfOfficeReasonList` | query | List OOO reasons | `packages/trpc/server/routers/viewer/ooo/outOfOfficeReasonList.handler.ts` |

### publicViewer - Public Endpoints
**Router File**: `packages/trpc/server/routers/publicViewer/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `publicViewer.session` | query | Get session info | `packages/trpc/server/routers/publicViewer/session.handler.ts` |
| `publicViewer.countryCode` | query | Get country code | `packages/trpc/server/routers/publicViewer/countryCode.handler.ts` |
| `publicViewer.submitRating` | mutation | Submit booking rating | `packages/trpc/server/routers/publicViewer/submitRating.handler.ts` |
| `publicViewer.markHostAsNoShow` | mutation | Mark host as no-show | `packages/trpc/server/routers/publicViewer/markHostAsNoShow.handler.ts` |
| `publicViewer.samlTenantProduct` | mutation | Get SAML tenant product | `packages/trpc/server/routers/publicViewer/samlTenantProduct.handler.ts` |
| `publicViewer.stripeCheckoutSession` | query | Get Stripe checkout session | `packages/trpc/server/routers/publicViewer/stripeCheckoutSession.handler.ts` |
| `publicViewer.ssoConnections` | query | Get SSO connections | `packages/trpc/server/routers/publicViewer/ssoConnections.handler.ts` |
| `publicViewer.checkIfUserEmailVerificationRequired` | query | Check email verification | `packages/trpc/server/routers/publicViewer/checkIfUserEmailVerificationRequired.handler.ts` |

### loggedInViewer - Logged-in User Specific
**Router File**: `packages/trpc/server/routers/loggedInViewer/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `loggedInViewer.stripeCustomer` | query | Get Stripe customer | `packages/trpc/server/routers/loggedInViewer/stripeCustomer.handler.ts` |
| `loggedInViewer.unlinkConnectedAccount` | mutation | Unlink connected account | `packages/trpc/server/routers/loggedInViewer/unlinkConnectedAccount.handler.ts` |
| `loggedInViewer.eventTypeOrder` | mutation | Update event type order | `packages/trpc/server/routers/loggedInViewer/eventTypeOrder.handler.ts` |
| `loggedInViewer.routingFormOrder` | mutation | Update routing form order | `packages/trpc/server/routers/loggedInViewer/routingFormOrder.handler.ts` |
| `loggedInViewer.teamsAndUserProfilesQuery` | query | Get teams and user profiles | `packages/trpc/server/routers/loggedInViewer/teamsAndUserProfilesQuery.handler.ts` |
| `loggedInViewer.connectAndJoin` | mutation | Connect and join | `packages/trpc/server/routers/loggedInViewer/connectAndJoin.handler.ts` |
| `loggedInViewer.addSecondaryEmail` | mutation | Add secondary email | `packages/trpc/server/routers/loggedInViewer/addSecondaryEmail.handler.ts` |
| `loggedInViewer.addNotificationsSubscription` | mutation | Add notification subscription | `packages/trpc/server/routers/loggedInViewer/addNotificationsSubscription.handler.ts` |
| `loggedInViewer.removeNotificationsSubscription` | mutation | Remove notification subscription | `packages/trpc/server/routers/loggedInViewer/removeNotificationsSubscription.handler.ts` |
| `loggedInViewer.markNoShow` | mutation | Mark as no-show | `packages/trpc/server/routers/loggedInViewer/markNoShow.handler.ts` |

### insights - Analytics & Insights
**Router File**: `packages/trpc/server/routers/viewer/insights/_router.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `insights.eventsByStatus` | query | Get events by status | `packages/trpc/server/routers/viewer/insights/eventsByStatus.handler.ts` |
| `insights.eventsTimeline` | query | Get events timeline | `packages/trpc/server/routers/viewer/insights/eventsTimeline.handler.ts` |
| `insights.popularEventTypes` | query | Get popular event types | `packages/trpc/server/routers/viewer/insights/popularEventTypes.handler.ts` |
| `insights.averageEventDuration` | query | Get average event duration | `packages/trpc/server/routers/viewer/insights/averageEventDuration.handler.ts` |
| `insights.membersWithMostCancelledBookings` | query | Get members with most cancellations | `packages/trpc/server/routers/viewer/insights/membersWithMostCancelledBookings.handler.ts` |
| `insights.membersWithMostBookings` | query | Get members with most bookings | `packages/trpc/server/routers/viewer/insights/membersWithMostBookings.handler.ts` |
| `insights.membersWithLeastBookings` | query | Get members with least bookings | `packages/trpc/server/routers/viewer/insights/membersWithLeastBookings.handler.ts` |
| `insights.teamListForUser` | query | Get team list for user | `packages/trpc/server/routers/viewer/insights/teamListForUser.handler.ts` |
| `insights.userList` | query | Get user list | `packages/trpc/server/routers/viewer/insights/userList.handler.ts` |
| `insights.eventTypeList` | query | Get event type list | `packages/trpc/server/routers/viewer/insights/eventTypeList.handler.ts` |
| `insights.recentRatings` | query | Get recent ratings | `packages/trpc/server/routers/viewer/insights/recentRatings.handler.ts` |
| `insights.membersWithMostNoShow` | query | Get members with most no-shows | `packages/trpc/server/routers/viewer/insights/membersWithMostNoShow.handler.ts` |
| `insights.membersWithHighestRatings` | query | Get members with highest ratings | `packages/trpc/server/routers/viewer/insights/membersWithHighestRatings.handler.ts` |
| `insights.membersWithLowestRatings` | query | Get members with lowest ratings | `packages/trpc/server/routers/viewer/insights/membersWithLowestRatings.handler.ts` |
| `insights.rawData` | query | Get raw analytics data | `packages/trpc/server/routers/viewer/insights/rawData.handler.ts` |
| `insights.getRoutingFormsForFilters` | query | Get routing forms for filters | `packages/trpc/server/routers/viewer/insights/getRoutingFormsForFilters.handler.ts` |
| `insights.routingFormsByStatus` | query | Get routing forms by status | `packages/trpc/server/routers/viewer/insights/routingFormsByStatus.handler.ts` |
| `insights.routingFormResponses` | query | Get routing form responses | `packages/trpc/server/routers/viewer/insights/routingFormResponses.handler.ts` |
| `insights.routingFormResponsesForDownload` | query | Get routing form responses for download | `packages/trpc/server/routers/viewer/insights/routingFormResponsesForDownload.handler.ts` |
| `insights.getRoutingFormFieldOptions` | query | Get routing form field options | `packages/trpc/server/routers/viewer/insights/getRoutingFormFieldOptions.handler.ts` |
| `insights.failedBookingsByField` | query | Get failed bookings by field | `packages/trpc/server/routers/viewer/insights/failedBookingsByField.handler.ts` |
| `insights.routingFormResponsesHeaders` | query | Get routing form response headers | `packages/trpc/server/routers/viewer/insights/routingFormResponsesHeaders.handler.ts` |
| `insights.routedToPerPeriod` | query | Get routed to per period | `packages/trpc/server/routers/viewer/insights/routedToPerPeriod.handler.ts` |
| `insights.routedToPerPeriodCsv` | query | Get routed to per period CSV | `packages/trpc/server/routers/viewer/insights/routedToPerPeriodCsv.handler.ts` |
| `insights.getUserRelevantTeamRoutingForms` | query | Get user relevant team routing forms | `packages/trpc/server/routers/viewer/insights/getUserRelevantTeamRoutingForms.handler.ts` |

### features - Feature Flags
**Router File**: `packages/trpc/server/routers/viewer/features.tsx`

| Endpoint | Type | Description | File Location |
|----------|------|-------------|---------------|
| `features.list` | query (public) | List all features | `packages/trpc/server/routers/viewer/features.handler.ts` |
| `features.map` | query | Feature map | `packages/trpc/server/routers/viewer/features.handler.ts` |

---

## REST API v1 Endpoints

**Base Path**: `/api/v1/`
**Main Handler Location**: `apps/api/v1/pages/api/v1/`
**Documentation**: https://developer.cal.com/api

All v1 endpoints support standard REST methods (GET, POST, PATCH, DELETE) where applicable.

### API Keys
**Base**: `/api/v1/api-keys`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/api-keys` | List API keys | `apps/api/v1/pages/api/v1/api-keys/index.ts` |
| POST | `/api/v1/api-keys` | Create API key | `apps/api/v1/pages/api/v1/api-keys/index.ts` |
| GET | `/api/v1/api-keys/[id]` | Get API key | `apps/api/v1/pages/api/v1/api-keys/[id]/index.ts` |
| PATCH | `/api/v1/api-keys/[id]` | Update API key | `apps/api/v1/pages/api/v1/api-keys/[id]/index.ts` |
| DELETE | `/api/v1/api-keys/[id]` | Delete API key | `apps/api/v1/pages/api/v1/api-keys/[id]/index.ts` |

### Attendees
**Base**: `/api/v1/attendees`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/attendees` | List attendees | `apps/api/v1/pages/api/v1/attendees/index.ts` |
| POST | `/api/v1/attendees` | Create attendee | `apps/api/v1/pages/api/v1/attendees/index.ts` |
| GET | `/api/v1/attendees/[id]` | Get attendee | `apps/api/v1/pages/api/v1/attendees/[id]/index.ts` |
| PATCH | `/api/v1/attendees/[id]` | Update attendee | `apps/api/v1/pages/api/v1/attendees/[id]/index.ts` |
| DELETE | `/api/v1/attendees/[id]` | Delete attendee | `apps/api/v1/pages/api/v1/attendees/[id]/index.ts` |

### Availabilities
**Base**: `/api/v1/availabilities`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/availabilities` | List availability schedules | `apps/api/v1/pages/api/v1/availabilities/index.ts` |
| POST | `/api/v1/availabilities` | Create availability | `apps/api/v1/pages/api/v1/availabilities/index.ts` |
| GET | `/api/v1/availabilities/[id]` | Get availability | `apps/api/v1/pages/api/v1/availabilities/[id]/index.ts` |
| PATCH | `/api/v1/availabilities/[id]` | Update availability | `apps/api/v1/pages/api/v1/availabilities/[id]/index.ts` |
| DELETE | `/api/v1/availabilities/[id]` | Delete availability | `apps/api/v1/pages/api/v1/availabilities/[id]/index.ts` |

### Availability
**Base**: `/api/v1/availability`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/availability` | Get user availability | `apps/api/v1/pages/api/v1/availability/index.ts` |

### Booking References
**Base**: `/api/v1/booking-references`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/booking-references` | List booking references | `apps/api/v1/pages/api/v1/booking-references/index.ts` |
| POST | `/api/v1/booking-references` | Create booking reference | `apps/api/v1/pages/api/v1/booking-references/index.ts` |
| GET | `/api/v1/booking-references/[id]` | Get booking reference | `apps/api/v1/pages/api/v1/booking-references/[id]/index.ts` |
| PATCH | `/api/v1/booking-references/[id]` | Update booking reference | `apps/api/v1/pages/api/v1/booking-references/[id]/index.ts` |
| DELETE | `/api/v1/booking-references/[id]` | Delete booking reference | `apps/api/v1/pages/api/v1/booking-references/[id]/index.ts` |

### Bookings
**Base**: `/api/v1/bookings`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/bookings` | List bookings | `apps/api/v1/pages/api/v1/bookings/index.ts` |
| POST | `/api/v1/bookings` | Create booking | `apps/api/v1/pages/api/v1/bookings/index.ts` |
| GET | `/api/v1/bookings/[id]` | Get booking | `apps/api/v1/pages/api/v1/bookings/[id]/index.ts` |
| PATCH | `/api/v1/bookings/[id]` | Update booking | `apps/api/v1/pages/api/v1/bookings/[id]/index.ts` |
| DELETE | `/api/v1/bookings/[id]` | Delete booking | `apps/api/v1/pages/api/v1/bookings/[id]/index.ts` |
| GET | `/api/v1/bookings/[id]/recordings` | Get booking recordings | `apps/api/v1/pages/api/v1/bookings/[id]/recordings.ts` |
| GET | `/api/v1/bookings/[id]/transcripts` | Get booking transcripts | `apps/api/v1/pages/api/v1/bookings/[id]/transcripts/index.ts` |
| GET | `/api/v1/bookings/[id]/transcripts/[recordingId]` | Get specific transcript | `apps/api/v1/pages/api/v1/bookings/[id]/transcripts/[recordingId].ts` |

### Connected Calendars
**Base**: `/api/v1/connected-calendars`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/connected-calendars` | List connected calendars | `apps/api/v1/pages/api/v1/connected-calendars/index.ts` |

### Credential Sync
**Base**: `/api/v1/credential-sync`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/credential-sync` | List credential syncs | `apps/api/v1/pages/api/v1/credential-sync/index.ts` |
| POST | `/api/v1/credential-sync` | Create credential sync | `apps/api/v1/pages/api/v1/credential-sync/index.ts` |
| GET | `/api/v1/credential-sync/[id]` | Get credential sync | `apps/api/v1/pages/api/v1/credential-sync/[id]/index.ts` |
| PATCH | `/api/v1/credential-sync/[id]` | Update credential sync | `apps/api/v1/pages/api/v1/credential-sync/[id]/index.ts` |
| DELETE | `/api/v1/credential-sync/[id]` | Delete credential sync | `apps/api/v1/pages/api/v1/credential-sync/[id]/index.ts` |

### Custom Inputs
**Base**: `/api/v1/custom-inputs`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/custom-inputs` | List custom inputs | `apps/api/v1/pages/api/v1/custom-inputs/index.ts` |
| POST | `/api/v1/custom-inputs` | Create custom input | `apps/api/v1/pages/api/v1/custom-inputs/index.ts` |
| GET | `/api/v1/custom-inputs/[id]` | Get custom input | `apps/api/v1/pages/api/v1/custom-inputs/[id]/index.ts` |
| PATCH | `/api/v1/custom-inputs/[id]` | Update custom input | `apps/api/v1/pages/api/v1/custom-inputs/[id]/index.ts` |
| DELETE | `/api/v1/custom-inputs/[id]` | Delete custom input | `apps/api/v1/pages/api/v1/custom-inputs/[id]/index.ts` |

### Destination Calendars
**Base**: `/api/v1/destination-calendars`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/destination-calendars` | List destination calendars | `apps/api/v1/pages/api/v1/destination-calendars/index.ts` |
| POST | `/api/v1/destination-calendars` | Create destination calendar | `apps/api/v1/pages/api/v1/destination-calendars/index.ts` |
| GET | `/api/v1/destination-calendars/[id]` | Get destination calendar | `apps/api/v1/pages/api/v1/destination-calendars/[id]/index.ts` |
| PATCH | `/api/v1/destination-calendars/[id]` | Update destination calendar | `apps/api/v1/pages/api/v1/destination-calendars/[id]/index.ts` |
| DELETE | `/api/v1/destination-calendars/[id]` | Delete destination calendar | `apps/api/v1/pages/api/v1/destination-calendars/[id]/index.ts` |

### Event Types
**Base**: `/api/v1/event-types`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/event-types` | List event types | `apps/api/v1/pages/api/v1/event-types/index.ts` |
| POST | `/api/v1/event-types` | Create event type | `apps/api/v1/pages/api/v1/event-types/index.ts` |
| GET | `/api/v1/event-types/[id]` | Get event type | `apps/api/v1/pages/api/v1/event-types/[id]/index.ts` |
| PATCH | `/api/v1/event-types/[id]` | Update event type | `apps/api/v1/pages/api/v1/event-types/[id]/index.ts` |
| DELETE | `/api/v1/event-types/[id]` | Delete event type | `apps/api/v1/pages/api/v1/event-types/[id]/index.ts` |

### Invites
**Base**: `/api/v1/invites`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/v1/invites` | Create invite | `apps/api/v1/pages/api/v1/invites/index.ts` |

### Me
**Base**: `/api/v1/me`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/me` | Get current user | `apps/api/v1/pages/api/v1/me/index.ts` |

### Memberships
**Base**: `/api/v1/memberships`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/memberships` | List memberships | `apps/api/v1/pages/api/v1/memberships/index.ts` |
| POST | `/api/v1/memberships` | Create membership | `apps/api/v1/pages/api/v1/memberships/index.ts` |
| GET | `/api/v1/memberships/[id]` | Get membership | `apps/api/v1/pages/api/v1/memberships/[id]/index.ts` |
| PATCH | `/api/v1/memberships/[id]` | Update membership | `apps/api/v1/pages/api/v1/memberships/[id]/index.ts` |
| DELETE | `/api/v1/memberships/[id]` | Delete membership | `apps/api/v1/pages/api/v1/memberships/[id]/index.ts` |

### Payments
**Base**: `/api/v1/payments`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/payments/[id]` | Get payment | `apps/api/v1/pages/api/v1/payments/[id]/index.ts` |

### Schedules
**Base**: `/api/v1/schedules`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/schedules` | List schedules | `apps/api/v1/pages/api/v1/schedules/index.ts` |
| POST | `/api/v1/schedules` | Create schedule | `apps/api/v1/pages/api/v1/schedules/index.ts` |
| GET | `/api/v1/schedules/[id]` | Get schedule | `apps/api/v1/pages/api/v1/schedules/[id]/index.ts` |
| PATCH | `/api/v1/schedules/[id]` | Update schedule | `apps/api/v1/pages/api/v1/schedules/[id]/index.ts` |
| DELETE | `/api/v1/schedules/[id]` | Delete schedule | `apps/api/v1/pages/api/v1/schedules/[id]/index.ts` |

### Selected Calendars
**Base**: `/api/v1/selected-calendars`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/selected-calendars` | List selected calendars | `apps/api/v1/pages/api/v1/selected-calendars/index.ts` |
| POST | `/api/v1/selected-calendars` | Create selected calendar | `apps/api/v1/pages/api/v1/selected-calendars/index.ts` |
| GET | `/api/v1/selected-calendars/[id]` | Get selected calendar | `apps/api/v1/pages/api/v1/selected-calendars/[id]/index.ts` |
| PATCH | `/api/v1/selected-calendars/[id]` | Update selected calendar | `apps/api/v1/pages/api/v1/selected-calendars/[id]/index.ts` |
| DELETE | `/api/v1/selected-calendars/[id]` | Delete selected calendar | `apps/api/v1/pages/api/v1/selected-calendars/[id]/index.ts` |

### Slots
**Base**: `/api/v1/slots`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/slots` | Get available slots | `apps/api/v1/pages/api/v1/slots/index.ts` |

### Teams
**Base**: `/api/v1/teams`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/teams` | List teams | `apps/api/v1/pages/api/v1/teams/index.ts` |
| POST | `/api/v1/teams` | Create team | `apps/api/v1/pages/api/v1/teams/index.ts` |
| GET | `/api/v1/teams/[teamId]` | Get team | `apps/api/v1/pages/api/v1/teams/[teamId]/index.ts` |
| PATCH | `/api/v1/teams/[teamId]` | Update team | `apps/api/v1/pages/api/v1/teams/[teamId]/index.ts` |
| DELETE | `/api/v1/teams/[teamId]` | Delete team | `apps/api/v1/pages/api/v1/teams/[teamId]/index.ts` |
| POST | `/api/v1/teams/[teamId]/publish` | Publish team | `apps/api/v1/pages/api/v1/teams/[teamId]/publish.ts` |

### Users
**Base**: `/api/v1/users`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/users` | List users | `apps/api/v1/pages/api/v1/users/index.ts` |
| POST | `/api/v1/users` | Create user | `apps/api/v1/pages/api/v1/users/index.ts` |
| GET | `/api/v1/users/[userId]` | Get user | `apps/api/v1/pages/api/v1/users/[userId]/index.ts` |
| PATCH | `/api/v1/users/[userId]` | Update user | `apps/api/v1/pages/api/v1/users/[userId]/index.ts` |
| DELETE | `/api/v1/users/[userId]` | Delete user | `apps/api/v1/pages/api/v1/users/[userId]/index.ts` |

### Webhooks
**Base**: `/api/v1/webhooks`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/v1/webhooks` | List webhooks | `apps/api/v1/pages/api/v1/webhooks/index.ts` |
| POST | `/api/v1/webhooks` | Create webhook | `apps/api/v1/pages/api/v1/webhooks/index.ts` |
| GET | `/api/v1/webhooks/[id]` | Get webhook | `apps/api/v1/pages/api/v1/webhooks/[id]/index.ts` |
| PATCH | `/api/v1/webhooks/[id]` | Update webhook | `apps/api/v1/pages/api/v1/webhooks/[id]/index.ts` |
| DELETE | `/api/v1/webhooks/[id]` | Delete webhook | `apps/api/v1/pages/api/v1/webhooks/[id]/index.ts` |

---

## App Router API Endpoints

**Base Path**: `/api/`
**Main Location**: `apps/web/app/api/` and `apps/web/pages/api/`

### Authentication
**Base**: `/api/auth/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/auth/setup` | Setup authentication | `apps/web/pages/api/auth/setup.ts` |
| POST | `/api/auth/signup` | User signup | `apps/web/pages/api/auth/signup.ts` |
| POST | `/api/auth/forgot-password` | Request password reset | `apps/web/pages/api/auth/forgot-password.ts` |
| POST | `/api/auth/reset-password` | Reset password | `apps/web/pages/api/auth/reset-password.ts` |
| GET/POST | `/api/auth/oidc` | OIDC authentication | `apps/web/pages/api/auth/oidc/[...oidc].ts` |
| GET/POST | `/api/auth/saml/authorize` | SAML authorization | `apps/web/pages/api/auth/saml/authorize.ts` |
| POST | `/api/auth/saml/callback` | SAML callback | `apps/web/pages/api/auth/saml/callback.ts` |
| POST | `/api/auth/saml/token` | SAML token | `apps/web/pages/api/auth/saml/token.ts` |
| GET | `/api/auth/saml/userinfo` | SAML user info | `apps/web/pages/api/auth/saml/userinfo.ts` |
| GET/POST | `/api/auth/oauth/token` | OAuth token | `apps/web/pages/api/auth/oauth/token.ts` |
| POST | `/api/auth/oauth/refreshToken` | OAuth refresh token | `apps/web/pages/api/auth/oauth/refreshToken.ts` |
| GET | `/api/auth/oauth/me` | OAuth user info | `apps/web/pages/api/auth/oauth/me.ts` |
| POST | `/api/auth/two-factor/totp/setup` | Setup TOTP 2FA | `apps/web/pages/api/auth/two-factor/totp/setup.ts` |
| POST | `/api/auth/two-factor/totp/enable` | Enable TOTP 2FA | `apps/web/pages/api/auth/two-factor/totp/enable.ts` |
| POST | `/api/auth/two-factor/totp/disable` | Disable TOTP 2FA | `apps/web/pages/api/auth/two-factor/totp/disable.ts` |

### Availability
**Base**: `/api/availability/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/availability/calendar` | Get calendar availability | `apps/web/pages/api/availability/calendar.ts` |

### Avatar
**Base**: `/api/avatar/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/avatar/[uuid]` | Get user avatar | `apps/web/pages/api/avatar/[uuid].ts` |

### Booking Management

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/cancel` | Cancel booking | `apps/web/pages/api/cancel.ts` |
| GET | `/api/verify-booking-token` | Verify booking token | `apps/web/pages/api/verify-booking-token.ts` |

### Cron Jobs
**Base**: `/api/cron/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/cron/webhookTriggers` | Trigger webhooks (cron) | `apps/web/pages/api/cron/webhookTriggers.ts` |
| GET | `/api/cron/syncAppMeta` | Sync app metadata (cron) | `apps/web/pages/api/cron/syncAppMeta.ts` |
| GET | `/api/cron/selected-calendars` | Sync selected calendars (cron) | `apps/web/pages/api/cron/selected-calendars.ts` |
| GET | `/api/cron/monthlyDigestEmail` | Send monthly digest (cron) | `apps/web/pages/api/cron/monthlyDigestEmail.ts` |
| GET | `/api/cron/credentials` | Sync credentials (cron) | `apps/web/pages/api/cron/credentials.ts` |
| GET | `/api/cron/checkSmsPrices` | Check SMS prices (cron) | `apps/web/pages/api/cron/checkSmsPrices.ts` |
| GET | `/api/cron/downgradeUsers` | Downgrade users (cron) | `apps/web/pages/api/cron/downgradeUsers.ts` |
| GET | `/api/cron/changeTimeZone` | Change timezone (cron) | `apps/web/pages/api/cron/changeTimeZone.ts` |
| GET | `/api/cron/calendar-cache-cleanup` | Cleanup calendar cache (cron) | `apps/web/pages/api/cron/calendar-cache-cleanup.ts` |
| GET | `/api/cron/bookingReminder` | Send booking reminders (cron) | `apps/web/pages/api/cron/bookingReminder.ts` |
| GET | `/api/cron/workflows/scheduleWhatsappReminders` | Schedule WhatsApp reminders (cron) | `apps/web/pages/api/cron/workflows/scheduleWhatsappReminders.ts` |
| GET | `/api/cron/workflows/scheduleSMSReminders` | Schedule SMS reminders (cron) | `apps/web/pages/api/cron/workflows/scheduleSMSReminders.ts` |
| GET | `/api/cron/workflows/scheduleEmailReminders` | Schedule email reminders (cron) | `apps/web/pages/api/cron/workflows/scheduleEmailReminders.ts` |

### Customer & Support

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/customer-card` | Get customer card | `apps/web/pages/api/customer-card.ts` |
| POST | `/api/intercom-hash` | Generate Intercom hash | `apps/web/pages/api/intercom-hash.ts` |
| POST | `/api/plain-hash` | Generate plain hash | `apps/web/pages/api/plain-hash.ts` |

### Email

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/email` | Send email | `apps/web/pages/api/email.ts` |

### Geolocation

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/geolocation` | Get geolocation data | `apps/web/pages/api/geolocation.ts` |

### Link Management

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/link` | Get link info | `apps/web/pages/api/link.ts` |

### Logo

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/logo` | Get logo | `apps/web/pages/api/logo.ts` |

### Me

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/me` | Get current user info | `apps/web/pages/api/me.ts` |

### SCIM
**Base**: `/api/scim/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| ALL | `/api/scim/v2.0/[...directory]` | SCIM 2.0 directory sync endpoints | `apps/web/pages/api/scim/v2.0/[...directory].ts` |

### Social

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/social/og/image` | Get Open Graph image | `apps/web/pages/api/social/og/image.ts` |

### Sync

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/sync/helpscout` | Sync with HelpScout | `apps/web/pages/api/sync/helpscout.ts` |

### Tasks

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/tasks/cleanup` | Cleanup tasks | `apps/web/pages/api/tasks/cleanup.ts` |
| GET | `/api/tasks/cron` | Task cron job | `apps/web/pages/api/tasks/cron.ts` |

### Teams
**Base**: `/api/teams/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/teams/create` | Create team | `apps/web/pages/api/teams/create.ts` |
| POST | `/api/teams/api/create` | Create API team | `apps/web/pages/api/teams/api/create.ts` |
| GET | `/api/teams/googleworkspace/add` | Add Google Workspace | `apps/web/pages/api/teams/googleworkspace/add.ts` |
| GET | `/api/teams/googleworkspace/callback` | Google Workspace callback | `apps/web/pages/api/teams/googleworkspace/callback.ts` |
| POST | `/api/teams/[team]/upgrade` | Upgrade team | `apps/web/pages/api/teams/[team]/upgrade.ts` |

### User

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/user/referrals-token` | Get referrals token | `apps/web/pages/api/user/referrals-token.ts` |
| GET | `/api/username` | Check username availability | `apps/web/pages/api/username.ts` |

### Version

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| GET | `/api/version` | Get API version | `apps/web/pages/api/version.ts` |

### Video

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/video/recording` | Handle video recording | `apps/web/pages/api/video/recording.ts` |
| GET | `/api/recorded-daily-video` | Get recorded Daily video | `apps/web/pages/api/recorded-daily-video.ts` |

### Webhook
**Base**: `/api/webhook/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/webhook/app-credential` | App credential webhook | `apps/web/pages/api/webhook/app-credential.ts` |

### Workflows
**Base**: `/api/workflows/`

| HTTP Method | Endpoint | Description | File Location |
|-------------|----------|-------------|---------------|
| POST | `/api/workflows/sms/user-response` | SMS user response | `apps/web/pages/api/workflows/sms/user-response.ts` |

---

## Notes

### Authentication
- **tRPC**: Session-based authentication via Next-Auth
- **REST API v1**: API key authentication via headers
- **App Router APIs**: Mixed (session, API keys, or public)

### Rate Limiting
All API endpoints implement rate limiting to prevent abuse.

### Versioning
- **REST API v1**: Versioned at `/api/v1/`
- **tRPC**: Feature-based namespacing
- **App Router**: No versioning (internal APIs)

### Access Control
- **Public**: No authentication required
- **Authenticated**: Requires valid session or API key
- **Admin**: Requires admin privileges
- **Org Admin**: Requires organization admin role

### HTTP Methods
- **tRPC**: All operations use POST
- **REST API v1**: Standard REST methods (GET, POST, PATCH, DELETE)
- **App Router**: Method varies by endpoint

---

**Generated**: 2025-11-11
**Excludes**: All appstore-related features and endpoints
