The CMS for the EKS website can be found at <https://evesedgwick.net/admin>.

Please find instructions below for editing each type of content on the website:

- [Work](#artwork-and-images)
  - [Artworks](#creating-an-artwork)
  - [Images](#creating-an-image)



## Artwork and Images

You will need to create at least two distinct entities in the CMS.

-   Artworks. This corresponds with a single work or item.
-   Images. You should make one image for each photograph you wish to display on the webpage. In most cases, a given artwork will have multiple images associated.

Start by decide on the name for your "album". This could be a catalog number and will likely correspond to a single artwork. However from the standpoint of the CMS it can be any continuous string of letter, numbers, and hyphens.

Record this album name somewhere, as you will need it for several of the below steps.

You may create Artworks and Images in any order, however it is preferred to start with the Artwork to avoid creating a "chicken or egg" situation in which you have created one or more Images but can't find them because there is no Artwork attached. All new Artworks will be immediately added to the index on the website, whereas Images have no such index.

Let's say you're going to create an Artwork with two documentation photos attached. Let's start with the Artwork.

## Creating an Artwork

Log in to the admin panel at [evekosofskysedgwick.net/admin](http://evekosofskysedgwick.net/admin).

From the main admin dashboard page, select "Artworks" from the panel on the left. Then click "New Artworks" to be taken to the Artwork creation screen.

You can now input several options related to the artwork in question.

**Type**

This is used in a similar way to the "Medium" field, but unlike that data point it is used to group Artworks on the list page. Current types in use include *artist's book*, *textile art*, and *collage*. Please use lower case.

**Title, Sub-Title, Medium, Year, Dimensions**

These correspond directly to displayed fields on the index and detail pages.

**Description**

Shown on the artwork detail page.

**Index Image**

A thumbnail-sized image which will be displayed next to the listing for this artwork on <https://evekosofskysedgwick.net/art/artworks/>

Please use the thumbnail size 120x150px. You may select the same thumbnail as will be uploaded to an associated Image.

**Related Albums**

This is where you will enter the album name you wrote down at the beginning of this process. If this name matches the **Album Name** entered on any of the Images in the database, that image will be displayed on the page for this artwork.

In our case, let's use the name *test-collage*. Click "Add related albums" to make a text entry field available. Now paste in your album name, *test-collage*. The interface will allow you to add multiple album names to an artwork, but the results of doing this are not known.

Now click "Save" to stage these changes. You may preview the results by clicking the "View Preview" link at the top-right of the CMS page, or by using the deploy preview link in Github.

Once satisfied with the information entered, please Publish the new artwork before continuing to the next step, where you will upload associated images.

## Creating an Image

From the main admin dashboard page, select "Images" from the panel on the left. Then click "New Images" to be taken to the Image creation screen.

Here you will see a dizzying array of entry fields.

**Title, Caption Title, and Caption** all correspond to fairly obvious fields on the page.

**Albums**

This is where you should enter the album name you previously decided on. Let's use the name *test-collage* as we did above. Click "Add albums" to make a text entry field available. Now paste in your album name, *test-collage*.

An image may belong to multiple albums, and if this is the case you can click "Add albums" again to add another field.

**Detail Page**

This is where you will configure the optional "detail page" which be accessible if a visitor clicks the "SEE MORE" link on a properly configure Image in the slideshow.

There are currently two ways to use the detail page:

-   *self*: When SEE MORE is clicked in the slideshow, a page belonging to the current image will be displayed. Additional details can be added below in **Body** and will be displayed on this page.
-   *image*: When SEE MORE is clicked in the slideshow, a page belonging to the selected Image will be shown. Similarly, a **Body** can be added to that associated Image and will be displayed on the detail page.
-   *none*: Default behavior. No SEE MORE link is displayed

Select the correct mode from the dropdown entitled "Select type of detail page" according to the behaviors above.

If using the "image" mode, choose the image to which you want to link by searching in the autocomplete menu. Please note, this value will be ignored unless the above menu shows "image".

**Image Files**

There are three image upload fields, corresponding to the three sizes of image that will be displayed on the site. You must resize the image files yourself, according to the specifications below. Click "Choose an image" to upload an image from your computer. Unlike in the blog editor, the file naming is not significant here (though you may wish to provide readable names for easier future reference).

Image sizes:

-   *Thumb*: 120x150px
-   *Medium*: height: 625px
-   *Full*: full-size image, no restrictions

**Body**

Long form text and images can be added here. In the future it may even be possible to add an album viewer. This information will only be displayed on the "Detail Page" and will not show up in the gallery viewer.

Click "Save" to create a draft of this Image.

To preview this image, use the preview link from Github or the Netlify CMS. You can navigate to the associated Artwork and should now see your saved image in the slideshow.