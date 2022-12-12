You will need to complete the following steps in order to feature on the melt website:

After creating a new pull request:

1. Add a black and white headshot to [this directory](https://github.com/meltgroup/melt_shared_web_res/tree/main/images/melt_headshots). If possible please try to match the dimensions of the existing images. If using [imagemagick](https://imagemagick.org/index.php) you can use the following: `mogrify -resize '400x400!' -colorspace Gray -quality 75 *.jpg`

2. Add a more zoomed out shot to [this directory](https://github.com/meltgroup/melt_shared_web_res/tree/main/images/melt_members). If possible please try to match the dimensions of the existing images. If using imagemagik you can use the following: `mogrify -resize 600 -quality 75 *.jpg`

3. Complete a markdown file for yourself based on existing entries in [this directory](https://github.com/meltgroup/melt_shared_web_res/tree/main/_melt_members)

4. If you are adding clients (or companies you have previously worked on) that are not already in [this list](https://github.com/meltgroup/melt_shared_web_res/tree/main/_clients) then

    1. Create a markdown file for the client here
    2. Find a square shaped logo for the client online
    3. Transform the logo using `mogrify -resize '300x300!' -colorspace Gray *.png`
    4. Add the logo to [this directory](https://github.com/meltgroup/melt_shared_web_res/tree/main/images/client_logos)
    5. Make sure that the logo filename and the markdown file name are the same (excluding the file extension) and in lowercase.
    6. Add the client name to the list in your personal markdown file.

5. If you need to add a service or tool that is not in the existing lists:

    1. Create the markdown file in [here](https://github.com/meltgroup/melt_shared_web_res/tree/main/_services) for services and [here](https://github.com/meltgroup/melt_shared_web_res/tree/main/_tools) for tools
    2. When adding a service be sure to link clients and related services.
    3. Update your personal markdown file to reference the tools and services.

6. Submit pull request for review

Naming convention throughout is `snake_case`

Once done you should look something like [this](https://www.coppelia.io/melt_members/duncan_stoddard)