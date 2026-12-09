# Binary Upload Boom

A small social network in the Instagram shape. Sign up, build a profile, post photos with captions, scroll the feed, and like what other people put up. This is the starter build I am extending in class while we move into apps with several related collections, users, posts, and next, comments.

**Live demo:** https://binary-upload-boom-ismail.onrender.com

## What it does

- Sign up and log in with Passport local auth, sessions stored in MongoDB
- Create a post with a title, a caption, and one image
- Images are uploaded through Multer to Cloudinary, and the post stores the image URL and the Cloudinary id, not the file itself
- A feed page, a profile page with your own posts, and a like button on posts
- Delete a post and its uploaded image record goes with it

## Built with

- Node.js and Express
- MongoDB Atlas with Mongoose, with User and Post models
- Passport local strategy, express-session with a Mongo session store
- EJS for the pages, Multer and Cloudinary for image uploads

## How to run it

1. Clone the repo and run `npm install`
2. Create a file named `.env` inside the `config` folder with your own values for PORT, DB_STRING, CLOUD_NAME, API_KEY, and API_SECRET. Use placeholders from your own MongoDB Atlas and Cloudinary accounts, never commit real keys to the repo
3. Run `npm start`
4. Open the port you set, for example http://localhost:2121

The hardest part so far was the upload chain. A photo passes through three systems before it shows on the page. Multer takes the file in, Cloudinary stores it, and MongoDB keeps only the URL and id. If any one of those three steps disagrees with the others, the post saves with a picture that does not exist, and the page has no idea why.

Comments are the next build. Right now the app has users and posts only, and the comments collection is being added as its own model with a user id and a post id on every comment.
