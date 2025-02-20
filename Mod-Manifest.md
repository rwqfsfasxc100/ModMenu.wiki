The last part to this involves sorting out a mod manifest file. An example one is provided that shows everything needed in it. All 14 keys are needed for it to work properly, so if you aren't using one, having it set to "" is perfectly fine.

the minimal layout goes as follows:
```
[package]

id="test.ExampleModConfigMod"
name="Example ModMenu Config Mod"
version="1.0.0"
description="A demonstratory mod to get to grips with adding info to the Mod Menu"
group="testing"
github_homepage="https://github.com/example/repo/"
github_releases="https://github.com/example/repo/releases/"
discord_thread="https://discord.gg/dv/"
nexus_page="https://www.nexusmods.com/dvringsofsaturn/mods/"
donations_page="https://example.url"
wiki_page="https://example.url"
custom_link="https://example.url"
custom_link_name="Example url for the custom link"
```
the quotes are left out from the example provided for ease of reading for this page. if you plan on using this, I would highly recommend reading them first.