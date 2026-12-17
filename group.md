---
layout: default
permalink: /group/
---

# Students

<div style="display: flex; flex-direction: row; gap: 60px; align-items: flex-start; flex-wrap: wrap; margin-bottom: 30px;">
  <div style="text-align: center;">
    <img src="https://connordilgren.github.io/assets/img/prof_pic-480.webp" alt="Connor Dilgren" style="width: 150px; height: 150px; object-fit: cover; border-radius: 8px;">
    <p style="margin-top: 10px; margin-bottom: 5px; font-weight: bold;"><a href="https://connordilgren.github.io/" target="_blank" rel="noopener">Connor Dilgren</a></p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">CS PhD</p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">Fall 2025-</p>
  </div>

  <div style="text-align: center;">
    <img src="https://step-cheng.github.io/pfp.jpg" alt="Stephen Cheng" style="width: 150px; height: 150px; object-fit: cover; border-radius: 8px;">
    <p style="margin-top: 10px; margin-bottom: 5px; font-weight: bold;"><a href="https://step-cheng.github.io/" target="_blank" rel="noopener">Stephen Cheng</a></p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">CS PhD</p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">Spring 2026-</p>
    <p style="margin: 0; font-size: 0.85em; color: #888;"></p>
  </div>
  <div style="text-align: center;">
    <img src="https://yiksiu-chan.github.io/assets/img/profile_pic.jpeg" alt="Yik Siu Chan" style="width: 150px; height: 150px; object-fit: cover; border-radius: 8px;">
    <p style="margin-top: 10px; margin-bottom: 5px; font-weight: bold;"><a href="https://yiksiu-chan.github.io/" target="_blank" rel="noopener">Yik Siu Chan</a></p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">CS PhD</p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">Fall 2026-</p>
    <p style="margin: 0; font-size: 0.85em; color: #888;">Co-advised with Hal Daumé III</p>
  </div>
  <div style="text-align: center;">
    <img src="https://dangne.github.io/assets/img/prof_pic-480.webp" alt="Dang Nguyen" style="width: 150px; height: 150px; object-fit: cover; border-radius: 8px;">
    <p style="margin-top: 10px; margin-bottom: 5px; font-weight: bold;"><a href="https://dangne.github.io/" target="_blank" rel="noopener">Dang Nguyen</a></p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">CS PhD</p>
    <p style="margin: 0; font-size: 0.9em; color: #666;">Fall 2026-</p>
    <p style="margin: 0; font-size: 0.85em; color: #888;">Co-advised with Tianyi Zhou</p>
  </div>
</div>

# Alumni

<div style="display: flex; align-items: center; gap: 12px; margin-bottom: 10px;">
  <img src="https://www.sw-agrawal.xyz/portrait.jpeg" alt="Swastik Agrawal" style="width: 50px; height: 50px; flex: 0 0 50px; object-fit: cover; border-radius: 50%;">
  <span><strong><a href="https://www.sw-agrawal.xyz/">Swastik Agrawal</a></strong>, B.S. 2026, CS &amp; Math → Startup</span>
</div>
<div style="display: flex; align-items: center; gap: 12px;">
  <img src="https://www.nishkal.xyz/me.jpg" alt="Nishkal Hundia" style="width: 50px; height: 50px; flex: 0 0 50px; object-fit: cover; border-radius: 50%;">
  <span><strong><a href="https://www.nishkal.xyz/">Nishkal Hundia</a></strong>, B.S. 2026, CS &amp; Math → PhD student at Boston University</span>
</div>

# Group Photos

<div style="position: relative; width: 600px; margin: 0;">
  <div style="position: relative; width: 600px; height: auto;">
    <img id="carouselImg" src="{{ site.baseurl }}/assets/group/sp26_01.jpg" alt="Group photo" style="width: 600px; height: auto; border-radius: 8px; display: block;">
  </div>
  <button onclick="previousPhoto()" style="position: absolute; left: -60px; top: 50%; transform: translateY(-50%); background: none; border: none; font-size: 32px; cursor: pointer; color: #666;">❮</button>
  <button onclick="nextPhoto()" style="position: absolute; right: -60px; top: 50%; transform: translateY(-50%); background: none; border: none; font-size: 32px; cursor: pointer; color: #666;">❯</button>
  <p id="photoCounter" style="text-align: left; margin-top: 10px; font-size: 0.9em; color: #666;">1 of 4</p>
</div>

<script>
  const photos = [
    "{{ site.baseurl }}/assets/group/sp26_01.jpg",
    "{{ site.baseurl }}/assets/group/sp26_02.jpeg",
    "{{ site.baseurl }}/assets/group/sp26_03.jpg",
    "{{ site.baseurl }}/assets/group/f26.jpg"
  ];
  let currentPhotoIndex = 0;

  function updatePhoto() {
    document.getElementById('carouselImg').src = photos[currentPhotoIndex];
    document.getElementById('photoCounter').textContent = (currentPhotoIndex + 1) + ' of ' + photos.length;
  }

  function nextPhoto() {
    currentPhotoIndex = (currentPhotoIndex + 1) % photos.length;
    updatePhoto();
  }

  function previousPhoto() {
    currentPhotoIndex = (currentPhotoIndex - 1 + photos.length) % photos.length;
    updatePhoto();
  }
</script>