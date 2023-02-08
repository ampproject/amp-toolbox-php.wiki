To release a new version of the amp-toolbox package, we need to publish a new release in GitHub. To do that, follow these steps:

- Review the changes from the last release and the merged pull requests in the current milestone.

- Ensure that there are no open issues in the current milestone.

- Go to https://github.com/ampproject/amp-toolbox-php/releases and click the "Draft a new release" button. 
<img src="https://user-images.githubusercontent.com/1541774/217534502-669b5e49-1601-4ffb-90df-62a94515d9ef.png" alt="Draft a new release" width="700">

- From the "Choose a tag" dropdown, enter the current milestone version number to create a new release tag. 
<img src="https://user-images.githubusercontent.com/1541774/217534987-8af4ccf9-a369-467b-b8da-b85008a5ba83.png" alt="New release tag" width="500">

- Click the "Generate release notes" button to automatically generate the release notes. 
<img src="https://user-images.githubusercontent.com/1541774/217535307-626571ed-a8e8-45cf-85a1-7db1cccb2a67.png" alt="Generate release notes" width="400">

- It will generate notes like this. 
<img src="https://user-images.githubusercontent.com/1541774/217536414-baf715fa-00f1-4929-9edb-a4770157b58e.png" alt="Generated notes" width="400">

- Format the "What's Changed" section according to the structure used in the version [0.2.0 release](https://github.com/ampproject/amp-toolbox-php/releases/tag/0.2.0). 
<img src="https://user-images.githubusercontent.com/1541774/217536667-980e17ae-4ca9-4c41-b5f4-47a6758237de.png" alt="Formatted notes" width="400">

- Click the "Publish release" button. 
<img src="https://user-images.githubusercontent.com/1541774/217536858-92647985-f70a-4bc6-ad72-03ac50f9a159.png" alt="Publish release" width="200">

- After that, the package will automatically publish in packagist.org. Verify that the latest version is listed at https://packagist.org/packages/ampproject/amp-toolbox. 
<img src="https://user-images.githubusercontent.com/1541774/217537175-cef27f13-148c-4e42-9e55-4158dada2933.png" alt="packagist.org version list" width="200">
