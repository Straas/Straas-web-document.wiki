Every StraaS member has his own resource access right and his purchase records.
Before using any API related to a StraaS member(e.g. check member's permission of a VOD),
you have to create a relation between your members and StraaS members. It is better
to construct the relation immediately when your new member signs up completely.

## Create a new member
To create a new StraaS member, you should get an account service token first
([How to get an account token?](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-an-account-service-token)).
Once you get the token then send a **POST** request to [Create New Member API]
(https://straas.github.io/StraaS-web-document/#member-create-new-member)
to create a new member.
```
curl -X POST --header "Content-Type: application/x-www-form-urlencoded" \
-d "id=<YOUR_MEMBER'S_ID>&email=<YOUR_MEMBER'S_EMAIL>" \
"https://cms.straas.io//api/v1/account/members"
```

A success response will look like this:
```
{
  "id": "your_member_id",
  "email": "yourmember@email.com"
}
```

The detail api reference please see [link](https://straas.github.io/StraaS-web-document/#member-create-new-member).