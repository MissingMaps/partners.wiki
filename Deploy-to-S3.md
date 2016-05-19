Brief outline to setup separate deploy to S3. This will set up a Partner page site on an S3 bucket. 

#### Key configuration files

- `_config.yml`
- `/partner` folder + `partner.md` file
- `.travis-s3sample.yml`

#### Steps

1. Duplicate repo to a private repo or another organization
2. Set up S3 bucket on AWS and configure your bucket for Static Website Hosting. [Follow this guide to set up your bucket](http://docs.aws.amazon.com/gettingstarted/latest/swh/getting-started-create-bucket.html). 
3. Create `partner.md` file in the `_partner` folder. Duplicate or copy and paste template yml content from `partner-example.md`. 
4. Configure `partner.md` information. Change variables and content. 
5. Edit site configuration file, `_config.yml`
  - Set `default_partner` to the the `partner` that was created.
6. Edit the `.travis-s3sample.yml`.
  - Set `DEPLOY_BRANCH` to the branch you want to use for deployment
  - Set `bucket` to the correct S3 bucket name
  - Set `region` to the correct bucket region
  - Set `repo` to the correct repo path
7. Configure and set up Travis
  - Enable Travis on the new repo
  - Add `AWS_ACCESS_KEY` to Settings
  - Add `AWS_SECRATE_KEY` to Settings