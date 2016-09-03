Se seu ambiente vagrant levanta sem problemas mas não é possível ver a pasta compartilhada em /vagrant, ou se as alterações do Host (seu PC) não estão indo direto para o Guest (Sua VM).

# Certifique-se de que está numa versão mais atual das configurações de ambiente.

Procure pelo seguinte trecho no Vagrantfile:

```ruby
  config.vm.synced_folder ".", "/vagrant", type: "rsync",
    rsync__auto: true
```

Rode um

    vagrant reload


E em um terminal separado, rode

    vagrant rsync-auto

Esse terminal com rsync-auto terá que ficar aberto com esse comando rodando o tempo too para que não haja mais problema.

![rsync-auto](https://docs.google.com/uc?authuser=0&id=0B0uzJNhWz_wtTVlVSmtYVWVEUzA&export=download)