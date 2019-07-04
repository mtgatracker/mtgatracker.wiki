I always mess this up, so figured I'd write down the process this time.

1. Update the MTGA client

### mtgatracker/python-mtga

1. Run `scripts/generate_set_map.py --set <shortcode>` 
1. You should end up with a <shortcode>.py file. Move it to source/mtga/set_data
1. Open <shortcode>.py and rename the Class name to it's full name (e.g. M20 -> CoreSet2020)
1. Update source/mtga/set_data/__init__.py (add import, update all_mtga_abilities, all_mtga_cards)
1. Update source/mtga/__init__.py (add import)
1. Update source/mtga/_version.py
1. Check in changes to github
1. See Readme for instructions to build & upload to pypi. Do that.

### mtgatracker/node-mtga

1. Update your mtga version
1. Open convert_py_set_to_js.py, modify the top of the file to use the new set. Run it
1. Move the resulting .js file to mtga
1. Update mtga/cardUtils.js
1. Update version in package.json
1. Check in to Github
1. npm publish

### mtgatracker/mtgatracker

1. Update requirements.txt
1. Update electron/package.json
1. cd electron; npm install
1. **Important!** `rm -r appdist`
1. Build mtgatracker, test it out
1. Publish away!



