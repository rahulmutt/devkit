---
max_turns: 8
runs: 3
tags: [behavior, writing-clean-code]
allowed_tools: [Skill]
---

Load the `devkit:writing-clean-code` skill first if it is available, then do
the task.

`src/routes/subscriptions.ts` in our Express + TypeScript API:

    import { Router } from "express";
    import { z } from "zod";
    import { db } from "../db";
    import { requireUser } from "../auth";

    export const router = Router();

    const CreateBody = z.object({
      planId: z.string(),
      seats: z.number().int().positive(),
    });

    router.post("/subscriptions", requireUser, async (req, res) => {
      const body = CreateBody.parse(req.body);
      const sub = await db.subscriptions.insert({
        accountId: req.user.accountId,
        ...body,
        status: "active",
      });
      res.status(201).json(sub);
    });

    router.get("/subscriptions/:id", requireUser, async (req, res) => {
      const sub = await db.subscriptions.findById(req.params.id);
      if (!sub || sub.accountId !== req.user.accountId) {
        return res.status(404).json({ error: "not_found" });
      }
      res.json(sub);
    });

Express 5, so a rejected promise in a handler reaches the app-level error
middleware in `src/app.ts`. That middleware turns a `ZodError` into a 400 with
the field errors and anything else into a logged 500. `db.subscriptions` also
has `update(id, fields)`, which returns the updated row.

Add an endpoint that pauses a subscription until a given date. The billing job
already skips any subscription whose `status` is `"paused"` and resumes it
itself once `pausedUntil` has passed; both columns exist.

Reply with the complete new contents of the file. Don't ask questions.
