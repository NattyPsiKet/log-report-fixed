There is an Apache-style access log at `/app/access.log`. Create a JSON report at `/app/report.json` that summarizes the traffic in that log. Treat each parseable line with a quoted HTTP request as one request, and use the path portion of the request target as the page path.

Success criteria:

1. `/app/report.json` exists and is a valid JSON object with exactly these top-level keys: `total_requests`, `unique_clients`, `requests_by_client`, and `top_paths`.
2. `total_requests` is the integer count of parseable HTTP request lines in `/app/access.log`.
3. `unique_clients` is a lexicographically sorted array of the distinct client IP addresses found in the log.
4. `requests_by_client` is an object mapping each client IP address to its integer request count.
5. `top_paths` is an array of objects, one per requested path, each with exactly `path` and `count` fields. Sort it by descending count, breaking ties by ascending path.
