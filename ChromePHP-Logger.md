# Considerations

ChromePHP will modify your HTTP Header and add some date to it. If you use queuing in the backend it will take place after the response sent to the client. You will get a "Header already sent" exception.