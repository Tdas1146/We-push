importScripts('https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js');
importScripts('https://www.gstatic.com/firebasejs/8.10.1/firebase-messaging.js');

const firebaseConfig = {
  apiKey: "AIzaSyAeEpcyJCD7boV68iD5wc-ZY3pqWFkp6XU",
  authDomain: "yuausjwjjsj.firebaseapp.com",
  projectId: "yuausjwjjsj",
  storageBucket: "yuausjwjjsj.firebasestorage.app",
  messagingSenderId: "992980739833",
  appId: "1:992980739833:web:59e19ecef297b8682e6428",
  measurementId: "G-VLEB6F6VC6"
};

firebase.initializeApp(firebaseConfig);
const messaging = firebase.messaging();

messaging.onBackgroundMessage(function(payload) {
  console.log('Received background message ', payload);
  const notificationTitle = payload.notification.title;
  const notificationOptions = {
    body: payload.notification.body,
    // WebExamCare বা আপনার পোর্টালের 16:9 রেশিওর কোনো লোগোর ডিরেক্ট লিংক এখানে দিন
    icon: 'https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhayuJbEff7Z61FBn7nFtY-QJp8Mq0O6xVCC_lMQNu63IcZUAAZFYWCUXrioX6dbkZNnJkv2LJrmm8cRmoOIDZqVqNzQEUyQ8lx4aQDa13eTQrvjyJbYx3xdD3VDiVZO1VyaZrXZMwjDrKJdfyobfaiT85_8h68q3kYWFeA8O6uQy2ZXeNH8RvE3raIS3Ur/s1600/favicon.png' 
  };

  self.registration.showNotification(notificationTitle, notificationOptions);
});
