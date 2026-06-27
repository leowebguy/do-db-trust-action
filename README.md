# Digital Ocean DB Trusted Sources API

Github action to add or remove the IP address of your github hosted runner, to
the list of the trusted sources of your digital ocean managed database. To be 
able to let the GH runner interact with your database.

## Input variables

See [action.yml](./action.yml) for more information.

* `action`: whether you want to `"add"` or `"remove"` the IP address to the trusted sources 
* `database_id`: The ID of your managed database (in UUID format). You can find it with `doctl databases list` (cf. [Digital Ocean Doc](https://docs.digitalocean.com/reference/doctl/reference/databases/list/))
* `digitalocean_token`: A personal access token to digital ocean. Find out [here](https://docs.digitalocean.com/reference/api/create-personal-access-token/) to know how to create one.

Best practice: Use GitHub Secrets to store the `database_id` and `digitalocean_token`.

## How to use it ?

In your workflow:

```yaml
# Step 1, add the IP address
- name: Add IP address to trusted source (managed database)
  uses: leowebguy/do-db-trust-action@main
  with:
    action: "add"
    database_id: ${{ secrets.DATABASE_ID }}
    digitalocean_token: ${{ secrets.DIGITALOCEAN_TOKEN }}

# Step 2, do whatever you need to do with you database
- name: Do something with you database
  run: echo "Migrating database"

# Step 3, remove the IP address
- name: Remove IP address to trusted source (managed database)
  uses: leowebguy/do-db-trust-action@main
  with:
    action: "remove"
    database_id: ${{ secrets.DATABASE_ID }}
    digitalocean_token: ${{ secrets.DIGITALOCEAN_TOKEN }}
```

## Info for devs

1. Clone this repo
2. `npm i`
3. Do the thing (code)
4. Build with `npm build`
5. commit & push
6. create pull request

or

1. Fork the project ^^

## TODO list

Probably never going to do this.

* [ ] Set up workflow to automatically build the action
* [ ] Let users the ability to choose the IP address they want to add/remove
* [ ] Let users the ability to choose the rule they want to add.
* [ ] finish the todo list
