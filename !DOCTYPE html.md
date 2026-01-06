<div dir="rtl"># </div>  
<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8">  
  <title>بودكاستي 🎧</title>  
  <style>  
    body {  
      margin: 0;  
      font-family: "Cairo", sans-serif;  
      background-color: #121212;  
      color: #ffffff;  
    }  
    header {  
      padding: 16px;  
      text-align: center;  
      font-size: 22px;  
      font-weight: bold;  
      background-color: #1e1e1e;  
      border-bottom: 1px solid #2a2a2a;  
    }  
    .stats {  
      text-align: center;  
      margin: 10px 0;  
      font-size: 14px;  
      color: #bbb;  
    }  
    .container {  
      padding: 16px;  
    }  
    .add-btn, .clear-btn {  
      width: 100%;  
      padding: 12px;  
      color: white;  
      border: none;  
      border-radius: 8px;  
      font-size: 16px;  
      cursor: pointer;  
      margin-bottom: 12px;  
    }  
    .add-btn { background-color: #7c4dff; }  
    .clear-btn { background-color: #f44336; }  
    .podcast-card {  
      background-color: #1e1e1e;  
      border-radius: 12px;  
      padding: 12px;  
      display: flex;  
      flex-direction: column;  
      gap: 8px;  
      margin-bottom: 16px;  
    }  
    .podcast-header {  
      display: flex;  
      gap: 12px;  
      align-items: center;  
    }  
    .podcast-image {  
      width: 60px;  
      height: 60px;  
      background-color: #333;  
      border-radius: 50%;  
      flex-shrink: 0;  
    }  
    .podcast-info {  
      flex: 1;  
    }  
    .podcast-title {  
      font-size: 16px;  
      font-weight: bold;  
      margin-bottom: 6px;  
    }  
    .progress-text {  
      font-size: 13px;  
      color: #bbb;  
      margin-bottom: 6px;  
    }  
    .progress-bar {  
      width: 100%;  
      height: 6px;  
      background-color: #333;  
      border-radius: 6px;  
      overflow: hidden;  
      margin-bottom: 6px;  
    }  
    .progress {  
      width: 0%;  
      height: 100%;  
      background-color: #7c4dff;  
    }  
    .episode-btn, .edit-btn, .delete-btn {  
      padding: 6px 10px;  
      color: white;  
      border: none;  
      border-radius: 6px;  
      cursor: pointer;  
      font-size: 13px;  
      margin-top: 4px;  
    }  
    .episode-btn { background-color: #4caf50; }  
    .edit-btn { background-color: #ffa500; }  
    .delete-btn { background-color: #f44336; }  
    .episode-btn:disabled { background-color: #666; cursor: default; }  
  </style>  
</head>  
<body>  
  
  <header>  
    🎧 بودكاستي  
  </header>  
  
  <div class="stats" id="stats">  
    عدد البرامج: 0 | مجموع الحلقات: 0  
  </div>  
  
  <div class="container">  
    <button class="add-btn" onclick="addPodcast()">➕ إضافة بودكاست</button>  
    <button class="clear-btn" onclick="clearAll()">🗑️ مسح كل البرامج</button>  
    <div id="podcastList"></div>  
  </div>  
  
  <script>  
    let podcasts = JSON.parse(localStorage.getItem('podcasts') || '[]');  
  
    function saveData() {  
      localStorage.setItem('podcasts', JSON.stringify(podcasts));  
    }  
  
    function updateStats() {  
      const totalPrograms = podcasts.length;  
      const totalEpisodes = podcasts.reduce((sum, pod) => sum + pod.total, 0);  
      document.getElementById('stats').textContent = `عدد البرامج: ${totalPrograms} | مجموع الحلقات: ${totalEpisodes}`;  
    }  
  
    function renderPodcasts() {  
      const podcastList = document.getElementById("podcastList");  
      podcastList.innerHTML = '';  
      podcasts.forEach((pod, index) => {  
        const card = document.createElement("div");  
        card.className = "podcast-card";  
        card.dataset.totalEpisodes = pod.total;  
        card.dataset.listened = pod.listened;  
  
        card.innerHTML = `  
          <div class="podcast-header">  
            <div class="podcast-image"></div>  
            <div class="podcast-info">  
              <div class="podcast-title">${pod.name}</div>  
              <div class="progress-text" id="progressText">${pod.listened} / ${pod.total}</div>  
              <div class="progress-bar">  
                <div class="progress" id="progressBar" style="width:${(pod.listened/pod.total)*100}%"></div>  
              </div>  
            </div>  
          </div>  
          <button class="episode-btn" onclick="markEpisodes(${index})" ${pod.listened>=pod.total?'disabled':''}>✅ سمعت حلقة</button>  
          <button class="edit-btn" onclick="editPodcast(${index})">✏️ تعديل الحلقات</button>  
          <button class="delete-btn" onclick="deletePodcast(${index})">🗑️ حذف البرنامج</button>  
        `;  
        podcastList.appendChild(card);  
      });  
      updateStats();  
    }  
  
    function addPodcast() {  
      let name = prompt("اكتب اسم البودكاست:");  
      if(!name) return;  
  
      let totalEpisodes = prompt("كم عدد الحلقات في البرنامج؟");  
      totalEpisodes = parseInt(totalEpisodes);  
      if(isNaN(totalEpisodes) || totalEpisodes <= 0) return alert("ادخل رقم صحيح");  
  
      podcasts.push({name:name, total:totalEpisodes, listened:0});  
      saveData();  
      renderPodcasts();  
    }  
  
    function markEpisodes(index) {  
      let pod = podcasts[index];  
      let remaining = pod.total - pod.listened;  
      let add = prompt(`كم حلقة سمعت الآن؟ (0-${remaining})`);  
      add = parseInt(add);  
      if(isNaN(add) || add < 0 || add > remaining) return;  
  
      pod.listened += add;  
      saveData();  
      renderPodcasts();  
    }  
  
    function editPodcast(index) {  
      let pod = podcasts[index];  
  
      let newListened = prompt("عدد الحلقات المسموعة الآن:", pod.listened);  
      newListened = parseInt(newListened);  
      if(isNaN(newListened) || newListened < 0) newListened = pod.listened;  
      if(newListened > pod.total) newListened = pod.total;  
      pod.listened = newListened;  
  
      let newTotal = prompt("عدد الحلقات الكلي:", pod.total);  
      newTotal = parseInt(newTotal);  
      if(isNaN(newTotal) || newTotal < pod.listened) newTotal = pod.total;  
      pod.total = newTotal;  
  
      saveData();  
      renderPodcasts();  
    }  
  
    function deletePodcast(index) {  
      if(confirm("هل تريد حذف هذا البرنامج؟")) {  
        podcasts.splice(index, 1);  
        saveData();  
        renderPodcasts();  
      }  
    }  
  
    function clearAll() {  
      if(confirm("هل تريد مسح كل البرامج؟")) {  
        podcasts = [];  
        saveData();  
        renderPodcasts();  
      }  
    }  
  
    renderPodcasts();  
  </script>  
  
</body>  
</html>  
