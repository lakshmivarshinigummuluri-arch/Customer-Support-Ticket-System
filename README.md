# Tickette


Tickette is a support ticketing system that handles customer inquiries. It also provides all of the contexts you need to resolve issues and allows you to categorize, prioritize, and assign customer tickets.


### Login with user credentials

Administrator
    
    email: admin@tickette.com
    password: admindemo
Agent
    
    email: agent@tickette.com
    password: agentdemo
Customer
    
    email: customer@tickette.com
    password: customerdemo

### Create a local SMTP server to test the email feature

Start an SMTP server in a new terminal.
```
python -m smtpd -n -c DebuggingServer localhost:1025
```

**Note:** It does not send the email out to the target email server, it just discards the email and prints out the email content on the console. If you want to send an email to your SMTP server like Gmail, update the `MAIL_SERVER` configuration in `config.py`.

## Running the Tests

To run all the tests at once, use the command:
```
python -m pytest -v
```

## Demonstrations

Login and sign up
![Login and Sign up](demo/login-and-signup.gif)

Create, update, comment, and delete ticket
![Ticket CRUD](demo/ticket.gif)

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Contact

Hazzill Rodriguez — [LinkedIn](https://www.linkedin.com/in/hazzillrodriguez/) — hazzillrodriguez@gmail.com
