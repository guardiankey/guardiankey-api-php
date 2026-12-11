# GuardianKey-api-php

INSTALATION AND USAGE
 
  First you need do a basic register. Yon can run register.php file or access:
  https://guardiankey.io/register

  You need include guardiankey.class.php in your code (eg: In post-auth page),
and adjust the variables in accord with your application. 

Please see "example2.php" for a example.

CLIENT IP BEHIND A PROXY OR LOAD BALANCER

  Set 'forwarded_for_position' in $GKconfig: the client IP position in
X-Forwarded-For, counted from the end. The first entries are written by the
client and can be forged, so they are never used.

  0 = ignore X-Forwarded-For, use REMOTE_ADDR (no proxy)
  1 = last entry (one nginx/HAProxy using $proxy_add_x_forwarded_for)
  2 = second to last (Google Cloud Load Balancer: "<client value>, <client IP>, <LB IP>")

  Add one for each extra proxy that appends to the header. Only accept traffic
coming from your proxies, or the header can be forged. If the key is missing,
REMOTE_ADDR is used. Older versions used the first X-Forwarded-For entry,
which the client can forge: if you are behind a proxy, set the key when
upgrading, or every event will carry the proxy IP.
