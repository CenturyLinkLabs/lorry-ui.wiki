## Introducing Lorry

Recently, Docker released the [Compose](http://blog.docker.com/tag/docker-compose/) tool for defining and running complex applications with Docker. The basic component of that tool is the file, docker-compose.yml.  We at CenturyLinkLabs had been big fans of [Fig](http://www.fig.sh/), the basis for Compose and the docker-compose.yml, but had always envisioned an utility that could facilitate creating the 'docker-compose.yml' files intuitively.

From that idea, we are happy to announce our latest project, [Lorry.io](https://lorry.io), a docker-compose.yml validator, editor and composer.

## Why Lorry?

We had primarily been writing the docker-compose.yml file by hand and had to keep going back to the [docker-compose YAML reference](https://docs.docker.com/compose/yml/) to get the syntax right. We ran into issues with bad indentation, kept forgetting which keys had string vs sequence values, and found it hard to remember all the keys that were available.  We quickly realized that to create multi-container based applications with Docker Compose,  a person not only needed an understanding of the YAML format itself but an understanding of the components and options available to create a valid docker-compose.yml.  Additionally, once a docker-compose file was created manually there was not a simple way to validate what was created was actually valid besides running it.

Recognizing that others could benefit from such a tool, we developed[Lorry.io](https://lorry.io).  Lorry allows you to import an existing docker-compose.yml file and validate it against a schema based on the rules provided by Docker. You can also create a docker-compose.yml file from scratch or see some examples of good and bad docker-compose.yml files.  Once editing is complete the file can easily be copied, shared or downloaded.

### Importing a YAML

If you are working on a "Dockerized" application, you probably already have a docker-compose.yml file that you use to run your app. In that case, you can use Lorry to import your YAML file either by pasting the contents of the file or uploading the file from your local machine.

![image](http://www.centurylinklabs.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-19-at-3.41.01-PM.png)

### Validations

Once you import your YAML file, Lorry performs schema validations on it. The YAML file is then displayed with line numbers and visually broken up into service blocks corresponding to each service in your app. If Lorry finds any issues, it will highlight the appropriate lines with errors. If you get an error, check the info (i) icon to understand what's wrong. In cases where the file has warnings related to the format of the values entered by the user, a squiggly underline with a popup explaining the warning message is displayed.

![image](http://www.centurylinklabs.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-19-at-3.35.55-PM.png)

### Fixing the YAML

After you have imported your YAML file and seen what Lorry has highlighted for you based on the validations, you can choose to edit the YAML file and fix the issues. You can edit one service block at a time by clicking the pencil icon from the action menu on the far right. You can also choose to delete the whole service block by clicking the delete (X) icon.

![image](http://www.centurylinklabs.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-19-at-3.37.59-PM.png)

Once you are in edit mode for a service block, you can see the errors with invalid keys highlighted in red. To fix the error, you can delete the key and its value by clicking the delete icon next to the item. You can add new key/value pairs by using the 'Add a key' dropdown. You can also add a new sequence value to an existing key, by clicking the appropriate '+ Add xxxxxx' link underneath the sequence. After you have made all your edits, you can save your changes or cancel your changes if you change your mind.

You can also look for help by hovering over the info icon for each key. In case of a service made from an image (as opposed to being built from source with the 'build' key), Lorry provides a convenient feature to search for an image on the Docker Hub, and add it along with the appropriate tag.

### Exporting the YAML

To use the YAML file that was created, you can either export and download it locally, copy it to the clipboard or save it as a Github Gist. As part of saving the YAML as a Github Gist, Lorry also provides a link to the YAML file that you can share with your friends.

### Starting from scratch

If you are new to Docker or new to running apps with Docker Compose, it is likely that you don't have a docker-compose.yml file yet. No worries. Lorry lets you create a docker-compose.yml file from scratch. Just select that option form the homepage. You can add as many service blocks as you want and then go through the edit/validate workflow as usual.

![image](http://www.centurylinklabs.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-19-at-3.39.27-PM.png)

If you are still not comfortable to start on your own, we have included some samples on the home page, that will showcase some of the basic uses cases. Feel free to peruse those samples, modify them to your needs and get started.

![image](http://www.centurylinklabs.com/wp-content/uploads/2015/05/Screen-Shot-2015-05-21-at-10.06.45-AM.png)

## Bridging the gap with Panamax

If you have been using our flagship project [Panamax](http://panamax.io/), you will be delighted to hear that Lorry supports importing the Panamax templates that you have already created or the ones that are [publicly](https://github.com/CenturyLinkLabs/panamax-public-templates) available. Just use the 'Import PMX Template' tab in Lorry to import your PMX template file. Lorry will import the PMX template and convert it to a docker-compose.yml file, ready for use.

Finally, as with all CenturyLink Labs projects Lorry.io is open source and licensed under the Apache 2 license.  Please check out our [Github project](https://github.com/CenturyLinkLabs/lorry-ui) and submit a pull request, and we welcome all contributions.
