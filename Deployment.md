# Node.js Server

The Express server can be deployed anywhere, we're using a Heroku instance. You have a lot of flexibility to use any Node.js host here, it's used pretty widely. Set up a free Heroku instance [here](https://www.heroku.com/).

You can deploy to Heroku by logging in with your GitHub account and linking a deploy branch on this repository to the Heroku instance, which will automatically pull from the deploy branch.

We are using `git subtree push` to push the subtree `server/` onto a deploy branch called `heroku`. The process is something like `git subtree push --prefix server <remote> <branch>`.

# Cloudinary CDN

We're currently using Cloudinary as our CDN for image upload. You can set up a free account [here](https://cloudinary.com/). Consider using a different CDN provider if you can find a better solution.

# Once you're done

Make sure to set up your `.env` file so the Node.js application has all the secret stuff to connect to all the application's services. There's a `.env.example` in the repository that lists everything you'll need to configure.