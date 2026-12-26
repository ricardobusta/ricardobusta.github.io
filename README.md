# busta.dev

Personal website built with Jekyll and published through GitHub Pages.

## Local setup

Use the Ruby version in `.ruby-version`, then install dependencies with `bundle install` and `npm ci`.

- Preview the site with `npm run build-serve`.
- Build the site with `npm run build`.
- Include draft posts with `npm run build-serve-drafts`.

## Project entries

Project cards are defined in `_projects/<year>/<slug>.md`. Use an ISO date such as `2026-02-01` for stable sorting. If only the month is known, use its first day for `date` and set `date_display` to the month and year.

Set `image_primary` and `image_secondary` to the generated WebP paths in `/assets/projects/`. Either field can be omitted to use the default image. Source images belong in `_srcassets/projects/<year>/`. Run `npm run generate-project-images` after adding or changing them, then update the paths in the project entry.

## UIkit assets

The site serves checked-in JavaScript from `assets/uikit/js` and compiles Sass from `_sass/uikit`. The checked-in CSS files in `assets/uikit/css` are also a copy of UIkit. GitHub Pages builds directly from these files, so installing npm packages alone does not update the published UIkit assets.

The UIkit version is pinned in `package-lock.json`. When updating it, run `npm ci`, copy the UIkit distribution files from `node_modules/uikit/dist/js` and `node_modules/uikit/dist/css` into the matching `assets/uikit` directories, and copy the contents of `node_modules/uikit/src/scss` into `_sass/uikit`. Commit the package files and copied assets together. Check that their version headers agree, then run `npm run build`.

## Dependencies

Use `bundle update` for Ruby dependency updates and `npm update` for npm dependency updates. Review and commit the resulting lockfile changes.
