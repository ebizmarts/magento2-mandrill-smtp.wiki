Since magento 2.4.8, magento removes laminas/laminas-email
This throws errors in di:compile

Now you don't need anymore the mandrill-smtp module, you can remove it and use this method
In the magento admin panel, go to Stores/Configuration
Then select Advanced/System and search for Mail Sending Settings

Configure the settings like this

![image](https://github.com/user-attachments/assets/38f10bec-01bf-4b06-b8fd-400fe029f7a2)

In Username put any mandrill valid user name

In Password put any valid mandrill API key

That's all, save it and now you can use mandrill