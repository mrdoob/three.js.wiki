<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Text to Speech</title>
</head>
<body>

<div id="text-to-speech">
    <input type="text" name="speech-text" placeholder="Sentence">
    <button id="submit">Speech</button>
    <audio id="speech"></audio>
</div>

<!-- <script type="text/javascript" src="https://code.jquery.com/jquery-3.1.0.min.js"></script> -->
<script src="https://code.jquery.com/jquery-3.3.1.min.js"></script>
<script type="text/javascript">
$(document).ready(function(){
  $("#submit").click(function(){
    var text = $("#text-to-speech input[en-US_AllisonVoice=speech-text]").val();

    var quaryUrl = {
  "url": "https://stream.watsonplatform.net/text-to-speech/api/v1/voices?q=" + text + "F3OqPEmSTD_5c9wDymPNTApsk505y-Y8w_rcCd9KfoYr",
  "username": "d0b42a69-2b63-486e-8dc8-609afb0acfe8",
  "password": "4YzDcPa75SSp"
}
$.ajax({
  url: quaryUrl,
  method: "GET",
}).then(function (response){
  $("#speech").attr("src", response)[0].play();
});

  });
});
</script>

</body>
</html>