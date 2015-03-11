# Summary
"glance image-list" was throwing ssl certificate errors and I see none of the
glance api calls were not working. 

I checked the keystone catalog to see the endpoint for glance, I see it has
https://undercloud-image.jiocloud.com:9292 in the public url (in fact for all
urls, where others have the domain jiocloudservices.com.

I run keystone endpoint-list with my admin credentials, and I see there are
multiple endpoints listed (some with jiocloudservices.com and others with
jiocloud.com). These multiple endpoints with different values, was breaking
keystone logic and was giving random results for catalog.

As I removed the wrong entries, keystone catalog just give right catalog and
thus glance command started working.

# Details
Glance image-list and any glance api requests were throwing error

```
hkumar@xyz1:~$ glance --debug image-list
curl -i -X GET -H 'User-Agent: python-glanceclient' -H 'Content-Type:
application/octet-stream' -H 'Accept-Encoding: gzip, deflate, compress' -H
'Accept: */*' -H 'X-Auth-Token: {SHA1}75cbde4db45a502ed15c56d0f420eac14b5f9970'
--cert None --key None
https://undercloud-image.jiocloud.com:9292/v1/images/detail?sort_key=name&sort_dir=asc&limit=20
Traceback (most recent call last):
  File "/usr/lib/python2.7/dist-packages/glanceclient/shell.py", line 590, in
main
    args.func(client, args)
  File "/usr/lib/python2.7/dist-packages/glanceclient/v1/shell.py", line 107, in
do_image_list
    utils.print_list(images, columns)
  File "/usr/lib/python2.7/dist-packages/glanceclient/common/utils.py", line
121, in print_list
    for o in objs:
  File "/usr/lib/python2.7/dist-packages/glanceclient/v1/images.py", line 196,
in paginate
    images, resp = self._list(url, "images")
  File "/usr/lib/python2.7/dist-packages/glanceclient/v1/images.py", line 62, in
_list
    resp, body = self.client.get(url)
  File "/usr/lib/python2.7/dist-packages/glanceclient/common/http.py", line 253,
in get
    return self._request('GET', url, **kwargs)
  File "/usr/lib/python2.7/dist-packages/glanceclient/common/http.py", line 208,
in _request
    raise exc.CommunicationError(message=message)
CommunicationError: Error finding address for
https://undercloud-image.jiocloud.com:9292/v1/images/detail?sort_key=name&sort_dir=asc&limit=20:
hostname 'undercloud-image.jiocloud.com' doesn't match either of
'*.jiocloudservices.com', 'jiocloudservices.com'
Error finding address for
https://undercloud-image.jiocloud.com:9292/v1/images/detail?sort_key=name&sort_dir=asc&limit=20:
hostname 'undercloud-image.jiocloud.com' doesn't match either of
'*.jiocloudservices.com', 'jiocloudservices.com'
```

I see keystone catalog shows below endpoints for glance

```
Service: image
+-------------+----------------------------------------------------+
|   Property  |                       Value                        |
+-------------+----------------------------------------------------+
|   adminURL  | https://undercloud-image.jiocloud.com:9292 |
|      id     |          144ad47e2a574dd2805bf584b2b2f258          |
| internalURL | https://undercloud-image.jiocloud.com:9292 |
|  publicURL  | https://undercloud-image.jiocloud.com:9292 |
|    region   |                     RegionOne                      |
+-------------+----------------------------------------------------+
```

I run keystone endpoint-list and saw that there are number of duplicate
endpoints for glance.

```
hkumar@xyz1:~$ keystone endpoint-list | grep image
| 645b9428798546a891543e837ae8fb73 | RegionOne |
https://undercloud-image.jiocloudservices.com:9292          |
https://undercloud-image.jiocloudservices.com:9292          |
https://undercloud-image.jiocloudservices.com:9292          |
07d8a81c391744c9a4a81b73f46b08dc |
| b22da3da14284fac96788f8cbbfd3062 | RegionOne |
https://undercloud-image.jiocloud.com:9292              |
https://undercloud-image.jiocloud.com:9292              |
https://undercloud-image.jiocloud.com:9292              |
07d8a81c391744c9a4a81b73f46b08dc |
| d274f3195f8f4b1d90cad3ba95274d4f | RegionOne |
https://undercloud-image.jiocloud.com:9292              |
https://undercloud-image.jiocloud.com:9292              |
https://undercloud-image.jiocloud.com:9292              |
07d8a81c391744c9a4a81b73f46b08dc |
```

I removed unwanted endpoints which fixed the issue

hkumar@xyz1:~$ keystone endpoint-delete b22da3da14284fac96788f8cbbfd3062
Endpoint has been deleted.
hkumar@xyz1:~$ keystone endpoint-delete d274f3195f8f4b1d90cad3ba95274d4f
Endpoint has been deleted.

Now I am able to run glance image-list

```
hkumar@uc1:~$ glance image-list
+--------------------------------------+---------------------------+-------------+------------------+-----------+--------+
| ID                                   | Name                      | Disk Format
| Container Format | Size      | Status |
+--------------------------------------+---------------------------+-------------+------------------+-----------+--------+
| d6b7854b-a0c9-47d3-a6ab-706eaed1364e | test-image             | qcow2
| bare              | 5814080   | active |
-------------------------------------------------------------------------------------------------------------------------
```

