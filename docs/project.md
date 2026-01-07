# Exercice Maison

## Overview

A web application that helps plan and log daily exercise activities for minimum equipment environments, e.g., home space with dumbbells and bench.

## Features

* configure
* plan
* log

## Support API

The application supports an API to add, modify, delete exercise activities.

## Tech Specs

* bun project (bun testing & http server)
* Vue / Vite 
* zod
* eslint
* prettier
* dotenvx - for encrypted .env files
* redis/valkey supprt (bun redis)
* REST routing to maintain activities, plans, and logs
* pino logger
* pm2 for process management and log rotation

## Exercise Data Model


```typescript
import { z } from 'zod';

/* eslint-disable no-unused-vars */
export enum BaseStatus {
  New = 'new',
  Pending = 'pending',
  Active = 'active',
  Inactive = 'inactive',
  Verified = 'verified', // Future use
  Deleted = 'deleted',
  Shipped = 'shipped', // Future use
  Completed = 'completed', // Future use
}
/* eslint-enable no-unused-vars */

export const BaseSchema = z.object({
  key: z.string().length(16),
  date_created: z.number(),
  last_updated: z.number(),
  version: z.number().gte(0),
  status: z.nativeEnum(BaseStatus),
});

/* eslint-enable no-unused-vars */
export const ActivitySchema = BaseSchema.extend({
    activity: z.string(),
    category: z.string(), // calis, dmbl, bnch, dbbnch
    daily_goal: z.number(),
    goal_units: z.string(), // count, seconds, minutes
    set_description: z.string(), // description rep/rep/rep <- set
    notes: z.string(),
    meta: details: z.record(z.string(), z.string()).optional(), // links to form videos
});

/* eslint-enable no-unused-vars */
export const ActivityLog = BaseSchema.exten({
    date: z.number(), // the day/date when the activity started
    activity: z.string(),
    category: z.string(), // calis, dmbl, bnch, dbbnch
    daily_goal: z.number(),
    goal_units: z.string(), // count, seconds, minutes
    set_description: z.string(), // description rep/rep/rep <- set
    logged_count: z.number(),
    logged_minutes: z.number(), // minutes after start date
    level: z.number(),  // easy -> hard = 1..5 (0..4)
    form: z.number(),  // good -> bad = 1..5 (0..4)
    notes: z.string(),
});
```

###### dpw | 2026.01.03
