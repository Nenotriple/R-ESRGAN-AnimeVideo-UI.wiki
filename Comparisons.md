# Still Frames
Here we can see various still frames compared with their source and other scaling factors.

It is important to note that R-ESRGAN always upscales by a factor of x4 and then scales the result down to match the desired factor.

The second row is a comparison against the above image. All images in the second row have been scaled down to their original size using my method. (After upscaling by the factor above) If you compare `x1` with `x2_scaled`, you can clearly see there are fewer jagged aliased lines. We can also see there's not much improvement using a factor greater x2, then scaling back down.

<table>
  <tr>
    <th>Source</th>
    <th>x1</th>
    <th>x2</th>
    <th>x3</th>
    <th>x4</th>
  </tr>
  <tr>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/eecc45b8-a535-4582-a039-f363029750c7" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/eecc45b8-a535-4582-a039-f363029750c7" alt="source"></a></td>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/96e973c7-bcdf-41e3-ae6b-f2a51bfc7a04" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/96e973c7-bcdf-41e3-ae6b-f2a51bfc7a04" alt="x1"></a></td>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/1c54a924-da67-4c20-9378-47acc1600718" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/1c54a924-da67-4c20-9378-47acc1600718" alt="x2"></a></td>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/645d76bd-bb7f-4118-a2fc-31b2389a1c64" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/645d76bd-bb7f-4118-a2fc-31b2389a1c64" alt="x3"></a></td>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/ec8e7f78-bc4b-4355-92b7-659c19c384a5" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/ec8e7f78-bc4b-4355-92b7-659c19c384a5" alt="x4"></a></td>
  </tr>
  <tr>
    <td>Scaled to original size</td>
    <td></td>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/9471cd97-468b-4dc1-a817-5445efc085c5" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/9471cd97-468b-4dc1-a817-5445efc085c5" alt="x2_scaled"></a></td>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/e235de7f-4931-4064-a58e-7047deec324b" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/e235de7f-4931-4064-a58e-7047deec324b" alt="x3_scaled"></a></td>
    <td><a href="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/850bd1ee-1423-4ca7-880f-1bc81ce8dd77" target="_blank"><img src="https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/850bd1ee-1423-4ca7-880f-1bc81ce8dd77" alt="x4_scaled"></a></td>
  </tr>
</table>

*(Click to open full-size image in a new tab)*

### Animated Comparisons
(200% normal size)

Here is an animated comparison of `x1` and `x2_scaled`.

x1 produces jagged aliased lines, I don't recommend it.

![x1-x2_Comparison](https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/55e5fd3e-14cc-4f42-af3a-c4d9afacd8e2)

Here is an animated comparison of `source` and `x2_scaled`.

If you look at the line just above the keypad, you can see the line reconstruction at work.

![Source-x2_scaled_Comparison](https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/80a1f7a7-bb5f-4144-b21a-aaa7cad21df0)

# Video 

<https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/d9cb8a41-8d15-4305-b7fe-c3eb777f7c9e>

<https://github.com/Nenotriple/R-ESRGAN-AnimeVideo-UI/assets/70049990/8ad8145c-2694-4607-91d0-9fd30bdc78ce>

*[Source for below comparisons.👇](https://github.com/xinntao/Real-ESRGAN/blob/master/docs/anime_video_model.md)*

<https://user-images.githubusercontent.com/17445847/145706977-98bc64a4-af27-481c-8abe-c475e15db7ff.MP4>

<https://user-images.githubusercontent.com/17445847/145707458-04a5e9b9-2edd-4d1f-b400-380a72e5f5e6.MP4>

<https://user-images.githubusercontent.com/17445847/145707055-6a4b79cb-3d9d-477f-8610-c6be43797133.MP4>

<https://user-images.githubusercontent.com/17445847/145783523-f4553729-9f03-44a8-a7cc-782aadf67b50.MP4>