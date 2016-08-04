### Update Production

**Update `mbc-transactional-email`**

- Once a change has been made to the master branch of a repo that needs to be deployed to production.
- Pause the queue that attached to the consumer that’s to be updated.
  - ssh to `mbc-php`
  - Use the alias `mb` to change users and directories
  - `sudo stop mbc-transactional-email-01`
  - Note, there’s often more than once daemon  running. Check with `ps axkjf` to see listing of all daemon processes on server.
  - `sudo stop mbc-transactional-email-02`
  - `sudo stop mbc-transactional-email-03`
- Pull the updated files by changing directory to `mbc-transactional-email`, `git pull`
- Rebuild with updated packages: `composer update` or to be safe:
  - `rm -fr vendor`
  - `rm composer.lock`
  - `composer install`
- Watch process at command line to ensure no obvious bugs have been introduced: `php mbc-transactional-email.php`
- If application appears to be performing as expected: 
  - `sudo start mbc-transactional-email-01`
  - `sudo start mbc-transactional-email-02`
  - `sudo start mbc-transactional-email-03`
- Keep an eye on `deadLetterQueue`