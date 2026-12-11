- The generation-queue worker cron is armed by an insert trigger and unschedules itself when the queue is empty — avoids keeping the database awake 24/7.

- AI girlfriend models are regular `model_costs` text rows using a low-cost Gateway chat model and a seeded persona prompt — they reuse normal chat routing and text-credit charging.
