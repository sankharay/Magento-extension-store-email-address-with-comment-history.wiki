Welcome to the Magento-extension-store-email-address-with-comment-history wiki!

this extension help you to store email address of admin user while he is adding comment on order.

Magento core does not store history who is adding comments under order so if you have few people in customercare its very difficult to find who is adding comments so i built this extension which help you to know who is comments

Please download this extension and install.

How to install :

1. copy this file under app/etc/module/SHAPP_Commenthistorystamp.xml
2. copy extension code under app/code/local/SHAPP/Commenthistorystamp
3. once you copy this code then you need to edit one file under adminhtml

app/design/adminhtml/default/default/template/sales/order/view/history.phtml

code : <?php if($_item->getusername()){ ?><br/><small><?php echo $this->__(‘Comment by: ‘) ?> <?php echo $_item->getusername(); ?></small><?php } ?>

<img width="1286" height="192" alt="1" src="http://www.sandeepsingh.us/wp-content/uploads/2015/01/11.png" class="alignnone size-full wp-image-754">

then after you can see result under Order comment history please check screenshot:

<img width="661" height="446" alt="2" src="http://www.sandeepsingh.us/wp-content/uploads/2015/01/21.png" class="alignnone size-full wp-image-755">