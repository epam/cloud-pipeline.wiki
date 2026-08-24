```
gitlab-rails runner "
t = User.find_by_username('root').personal_access_tokens.create(
      name: 'CloudPipeline',
      impersonation: true,
      expires_at: 365.days.from_now,
      scopes: ['read_user','read_repository','api','read_api','write_repository','sudo'])
puts(t.persisted? ? t.token : t.errors.full_messages.join(', '))
"
```