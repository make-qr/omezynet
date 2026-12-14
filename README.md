# Omezy Journal

Jekyll source for https://omezy.net/. Articles migrated from the former Omezy chat site keep their original .html paths. Chat links use the Minglezy URL in _config.yml.

## Build

    bundle install
    bundle exec jekyll build --strict_front_matter

The static site is generated in _site/. Run bundle exec jekyll serve to preview.

## Production

As of 2026-12-14, omezy.net is served by Express on Fly.io. Build with JEKYLL_ENV=production so the AdSense publisher tag and script are included. Serve the checked-in ads.txt at /ads.txt. Use the static build as the document root when switching the domain. Keep a rollback target for the prior app. Verify the sitemap paths and Chat links on the candidate host before switching traffic. The privacy and terms URLs contain archived policies for the former chat service.
