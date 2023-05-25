## Testing on readthedocs

Sometimes a branch / feature can build fine locally but fail in production on readthedocs. Therefore it is always a good idea to test the implementation before it goes into production. Here is how to do that.

0. push your branch to origin, if you haven't already.
1. Log in to our readthedocs page at readthedocs.com (for business). The login info was shared in a separate message.
2. Navigate to "tidy3d-docs", typically the 3rd repo down on the list.
<img width="741" alt="image" src="https://github.com/flexcompute-readthedocs/tidy3d-docs/assets/92756888/bfeecc51-7f2e-4f53-aed6-b735087a92ec">

3. Navigate to "versions" 
<img width="653" alt="image" src="https://github.com/flexcompute-readthedocs/tidy3d-docs/assets/92756888/48061b6a-29a1-4395-8711-c5b3e1463ae5">

4. scroll down to the "activate a version" list and find the version associated with your branch name, eg. for `feature/custom_sitemap` it looks like
<img width="971" alt="image" src="https://github.com/flexcompute-readthedocs/tidy3d-docs/assets/92756888/943c4f0a-ff33-4409-8e29-2f9061cf8bf0">

click "activate"

5. change to "active", "hidden" and "public". This means that the site will be built and anyone can view it with the right URL, but it will be only accessible via the direct link.
<img width="599" alt="image" src="https://github.com/flexcompute-readthedocs/tidy3d-docs/assets/92756888/032d4d1d-b10b-46fc-b7f0-400f465e8c86">

click "save"

6. The version should now be on the "active versions" list just above.
<img width="1155" alt="image" src="https://github.com/flexcompute-readthedocs/tidy3d-docs/assets/92756888/b278dd21-8594-4c7b-8f15-8efb264d3efa">

7. Navigate to "builds", select this new version and build it. 
<img width="552" alt="image" src="https://github.com/flexcompute-readthedocs/tidy3d-docs/assets/92756888/f19f1a66-7c5a-4e3f-be71-8ac07a1d6c18">

8. After about 15 minutes, the build should complete and you can view it through "view docs" link. If it errors, we need to look into the issue.

9. Look over the build and verify that some of the pages look correct, especially the "examples"

10. After this branch is merged into develop, either delete the branch or remove it from 'active' versions on readthedocs (to avoid too many active branches being present over time)
