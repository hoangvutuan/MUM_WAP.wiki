


function pageLoad(){
	
	var buttonCreateAccount=document.getElementById("createNewAccount");
	var mytextarea=document.getElementById("mytextarea");


	var accountInfoList = [];
    var accountModule = (function () {
		var nameModule="aaa";
		var balanceModule=1000;;
		
		function AccountModule(name, deposit) {
            nameModule = name;
            balanceModule = deposit;
        }
        function Account(name, deposit) {
            this.name = name;
            this.balance = deposit;
        }
		Account.prototype.getName1=function(){
			return this.name;
		}
  
        return {
            createAccount: function (name, deposit) {
                return new Account(name, deposit);
            },
			description: function (){
				return "Account name:"+nameModule+" Balance:"+balanceModule;
			},
			getName2: function(){
				return nameModule;
			},
			value: function(){
				return "hi";
			}

        }
        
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
            //textareaValue += "Account:"+account.name+" "+"Balance:"+account.balance +"\n";
        }
		mytextarea.value = textareaValue;
		alert(accountModule.getName2());//OK
		alert(account.getName1());
		alert(accountModule.description());
	};

};

window.onload = pageLoad;
