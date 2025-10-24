# PostHog Integration Setup

This document describes the PostHog integration that has been added to this Next.js app router todo application.

## Overview

PostHog has been integrated to provide comprehensive analytics tracking, including:
- Product analytics (custom event tracking)
- Session replay
- Error tracking
- User identification
- Both client-side and server-side event tracking

## Configuration

### Environment Variables

Update `.env.local` with your PostHog credentials:

```env
NEXT_PUBLIC_POSTHOG_KEY=<your_posthog_project_api_key>
NEXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

Get your PostHog API key from your [PostHog project settings](https://app.posthog.com/project/settings).

### Files Added/Modified

1. **instrumentation-client.ts** - Client-side PostHog initialization with reverse proxy
2. **lib/posthog-server.ts** - Server-side PostHog client helper
3. **next.config.mjs** - Configured reverse proxy for reliable event tracking
4. **.env.local** - PostHog environment variables
5. **.posthog-events.json** - Event tracking plan documentation
6. **app/page.tsx** - Added client-side event tracking and user identification
7. **app/api/users/[userId]/todos/route.ts** - Added server-side event tracking
8. **app/api/users/[userId]/todos/[itemId]/route.ts** - Added server-side event tracking

## Events Being Tracked

### Client-Side Events

1. **todos_loaded** - When todos are successfully loaded
   - Properties: `userId`, `todoCount`

2. **todo_created** - When a user creates a new todo
   - Properties: `userId`, `todoId`, `todoTitle`, `totalTodos`

3. **todo_completed** - When a user marks a todo as complete
   - Properties: `userId`, `todoId`, `todoTitle`, `newStatus`

4. **todo_uncompleted** - When a user marks a todo as incomplete
   - Properties: `userId`, `todoId`, `todoTitle`, `newStatus`

5. **todo_deleted** - When a user deletes a todo
   - Properties: `userId`, `todoId`, `todoTitle`, `wasCompleted`, `remainingTodos`

### Error Events (Client-Side)

1. **todos_fetch_failed** - When fetching todos fails
2. **todo_creation_failed** - When creating a todo fails
3. **todo_update_failed** - When updating a todo fails
4. **todo_delete_failed** - When deleting a todo fails

All error events include error details and use `posthog.captureException()` for comprehensive error tracking.

### Server-Side Events

1. **api_todos_fetched** - When todos are retrieved via API
   - Properties: `userId`, `todoCount`

2. **api_todo_created** - When a todo is created via API
   - Properties: `userId`, `todoId`, `todoTitle`

3. **api_todo_updated** - When a todo is updated via API
   - Properties: `userId`, `todoId`, `completed`

4. **api_todo_deleted** - When a todo is deleted via API
   - Properties: `userId`, `todoId`

## User Identification

Users are identified using the `posthog.identify()` method on page load with the userId "user123". Both client-side and server-side events use matching distinct IDs to correlate user behavior across domains.

## Reverse Proxy

A reverse proxy has been configured to route PostHog requests through `/ingest` to improve reliability and avoid tracking blockers. The configuration is in `next.config.mjs`.

## Testing

To test the integration:

1. Start the development server: `npm run dev`
2. Open the app in your browser
3. Perform various actions (add, complete, delete todos)
4. Check your PostHog dashboard to see events being captured

Enable debug mode in development by checking the console logs.

## Features Enabled

- **Automatic pageview tracking** - Enabled via `defaults: '2025-05-24'`
- **Session recording** - Automatically enabled
- **Error tracking** - Enabled via `capture_exceptions: true`
- **Debug mode** - Enabled in development environment

## Best Practices Followed

1. ✅ User identification on both client and server with matching distinct IDs
2. ✅ Comprehensive error tracking with `captureException()`
3. ✅ Rich event properties for detailed analytics
4. ✅ Reverse proxy configuration for reliability
5. ✅ Separate client and server-side tracking
6. ✅ Event documentation in `.posthog-events.json`
7. ✅ Server-side PostHog client properly initialized with `flushAt: 1` and `flushInterval: 0`
8. ✅ Proper shutdown of PostHog client after server-side captures

## Next Steps

1. Replace placeholder PostHog credentials in `.env.local` with your actual project API key
2. Test the integration in your PostHog dashboard
3. Customize event properties based on your analytics needs
4. Consider adding feature flags or A/B testing experiments
