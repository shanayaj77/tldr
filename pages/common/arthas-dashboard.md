# arthas-dashboard

> Show the real-time system dashboard with thread, memory, and runtime statistics.
> See also: `arthas`.
> More information: <https://arthas.aliyun.com/en/doc/dashboard.html>.

- Show the real-time dashboard (press `Ctrl + C` to exit):

`dashboard`

- Refresh the dashboard every second:

`dashboard -i 1000`

- Refresh the dashboard every 10 seconds:

`dashboard -i 10000`

- Refresh the dashboard 3 times, then exit:

`dashboard -i 1000 -n 3`

- Show the dashboard once, then exit:

`dashboard -n 1`
