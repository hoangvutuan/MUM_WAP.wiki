


function pageLoad(){
	
	var buttonCreateAccount=document.getElementById("createNewAccount");
	var mytextarea=document.getElementById("mytextarea");


	var accountInfoList = [];
    var accountModule = (function () {

        function Account(name, deposit) {
            this.name = name;
            this.balance = deposit;
        }
		
		Account.prototype.myToString=function(){
			return "Account:"+this.name+" "+"Balance:"+this.balance;
		}
  
        return {
            createAccount: function (name, deposit) {
                return new Account(name, deposit);
            }
        };
        
    })();
	 
	
	var buttonCreateAccount=document.getElementById("createNewAccount");
	var mytextarea=document.getElementById("mytextarea");

	
	buttonCreateAccount.onclick=function(){
		
			
		var accountName= document.getElementById("accountName");
        var deposit = document.getElementById("deposit");


        // Create new account.
        var account = accountModule.createAccount(accountName.value.trim(), deposit.value.trim());
        accountInfoList.push(account);

        
        var textareaValue = "";
        for (var i = 0; i < accountInfoList.length; i++) {
            var account = accountInfoList[i];
            textareaValue += account.myToString() +"\n";
        }
		mytextarea.value = textareaValue;

	};

};

window.onload = pageLoad;
