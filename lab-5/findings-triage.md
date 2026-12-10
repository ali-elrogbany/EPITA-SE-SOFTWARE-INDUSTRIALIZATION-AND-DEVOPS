# SYNTHETIC-1: HTTP parser, critical

## Owner

The reponsible is probably the service team that owns the app. If the parser comes from the base image or web server layer like nginx or gunicorn, the platform team should upgrade the version and the service team rebuilds.

## Fix

Upgrade to the patched version, rebuild, run tests, and ship.

# SYNTHETIC-2: build-only compiler, high

## Owner

The platform / DevOps team that owns the build images and CI pipeline.

## Fix

1. Find out whether the compiler is in the final image
2. If it's absent, mark it "not affected" with a short justification rather than leaving it open.
3. If it's present, use a multi-stage build so the compiler stays in the build stage.
4. Scan the runtime image.

# SYNTHETIC-3: optional library, medium

## Owner

The service team investigates, since they know whether the library is used.

## Fix

1. Determine whether it's actually installed and loaded, using the lockfile or dependency tree.
2. If it's unused, remove it. If it's optional, disable the feature or drop the dependency.
3. If it's needed, look for an alternative library.
4. If you must live with it, record a time-boxed risk acceptance with a review date, and watch the upstream advisory for a patch.
5. Until reachability is known, track it as "under investigation", with a deadline for the investigation itself.
