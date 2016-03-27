# Welcome to the libtelegrambot wiki!

**Functions that we have working now**

* `telegram_getMe()`
 
* `telegram_getUpdates()`

* `telegram_getFile()`


***


	User *user;
	user = telegram_getMe();
	if(!telegram_is_error())	{
		printf("username: %s\n",user->username);
	}




	int i = 0;
	Updates *updates;
	updates = telegram_getUpdates();
	if(!telegram_is_error())	{
		while(i < updates.length)	{
			printf("Message from %s (%i) @ chat: %i\n%s\n",updates->list[i]->item.message->from->username,updates->list[i]->item.message->from->id,updates->list[i]->item.message->chat->id,updates->list[i]->item.message->text);
			i++;
		}
	}



**Functions that we have under construction now**

* `telegram_sendMessage()`
