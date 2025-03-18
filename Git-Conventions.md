Everyone uses github desktop except for Mo (as he is more comfortable using the terminal).

## Branches
When working on a new feature we create a new branch.<br>
When importing new importing and testing new assets we create a new branch.<br>

| Prefix            | Description | 
| --------------    | ----------- | 
| feature/ | When developers create a new branch for a new feature. | 
| art/ | When artists create a new branch for Art.         | 
| vfx/ | When a branch is created for VFX. |

## Pull requests
Always choose the develop branch as the target branch.

## Draft
We use draft pull requests for when you want feedback on your work but the branch is not ready for merging.

If you marked your pull request ready for review but you've changed your mind, please convert the pull request back to draft.

## Ready
When a pull request is ready for review and not on draft, it will be merged when possible.

Note: When a pull request is merged the branch will be deleted, so create a new branch from develop if you want to continue working.

## Agreements

List of agreements:
* We work on seperate branches and make pull requests for every feature or fix.
* The dev lead checks on all conventions in general and on script logic before it is merged.
* The art lead checks if all art follows the styleguide before it is merged.
* The art lead checks if all assets follow the asset naming convention before it is merged.
* The feature or fix should be tested by the pull request author and someone else before it is merged.
* The latest version of the develop branch should be merged in the feature or fix branch before it is merged.
* Either Miyaki or Mo is in charge of fixing any git related issues.
* Miyaki is in charge of ensuring everyone is adhering to the conventions and helps artists when they forgot how git works.