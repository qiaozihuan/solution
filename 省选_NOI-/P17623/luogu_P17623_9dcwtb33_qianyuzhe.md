讲一下我的很劣的构造。

当 $k=0$ 时，全放 $1$ 是一组可行的解。

否则，显然当 $\lfloor\log_2 k\rfloor>\lfloor\log_2 n\rfloor$ 时无解。

否则，设 $b=2^{\lfloor\log_2 k\rfloor},a=k-b$，我们希望构造出 $a\oplus b=k$。

利用 $a<b$，我们分两类构造。

- $n$ 为偶数。

$$1,2\dots,2,2,\dots,a-1,a+1,\dots,b-1,0,a$$

- $n$ 为奇数。

$$2,1,3\dots,3,3,\dots,a-1,a+1,\dots,b-1,0,a$$

当 $a$ 较小时会出错，我们特判一下即可。异或按模 $4$ 分类有很好的性质，可以写个爆搜找规律构造。

::::success[AC code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,a,b,i;
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>k;
	if(k&&__lg(k)>__lg(n))return cout<<-1,0;
	if(n==2&&k==2)return cout<<-1,0;
	if(!k){
		while(n--)cout<<"1 ";
		return 0;
	}
	if(k==1){
		if(n%4==1||n%4==2)for(i=n;i--;)cout<<"0 ";
		if(n%4==3){
			for(i=n-1;i--;)cout<<"0 ";
			cout<<1;
		}
		if(n%4==0){
			for(i=n-2;i--;)cout<<"0 ";
			cout<<"1 1";
		}
		return 0;
	}
	if(k==2){
		if(n%4==0){
			for(i=n-1;i--;)cout<<"0 ";
			cout<<1;
		}
		if(n%4==3){
			for(i=n-2;i--;)cout<<"0 ";
			cout<<"1 0";
		}
		if(n%4==1||n%4==2){
			cout<<1;
			for(i=n-2;i--;)cout<<" 0";
			cout<<" 1";
		}
		return 0;
	}
	if(k==3){
		if(n%4==0){
			for(i=n-4;i--;)cout<<"0 ";
			cout<<"1 0 0 1";
		}
		if(n%4==1){
			for(i=n-2;i--;)cout<<"0 ";
			cout<<"1 0";
		}
		if(n%4==2){
			for(i=n-1;i--;)cout<<"0 ";
			cout<<1;
		}
		if(n%4==3){
			for(i=n-2;i--;)cout<<"0 ";
			cout<<"2 1";
		}
		return 0;
	}
	b=1<<__lg(k);
	a=k-b;
	if(!a){
		if(n%4==0){
			for(i=n-b;i--;)cout<<"0 ";
			for(i=0;i<b;i++)cout<<i<<' ';
		}
		if(n%4==1){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<1;
			for(i=b-1;i>1;i--)cout<<' '<<i;
			cout<<" 0";
		}
		if(n%4==2){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<"0 1";
			for(i=b-1;i>1;i--)cout<<' '<<i;
		}
		if(n%4==3){
			for(i=n-b;i--;)cout<<"0 ";
			for(i=1;i<b;i++)cout<<i<<' ';
			cout<<0;
		}
		return 0;
	}
	if(a==1){
		if(n%4==0){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<"0 1";
			for(i=b-1;i>1;i--)cout<<' '<<i;
		}
		if(n%4==1){
			for(i=n-b;i--;)cout<<"0 ";
			for(i=1;i<b;i++)cout<<i<<' ';
			cout<<0;
		}
		if(n%4==2){
			for(i=n-b;i--;)cout<<"0 ";
			for(i=0;i<b;i++)cout<<i<<' ';
		}
		if(n%4==3){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<1;
			for(i=b-1;i>1;i--)cout<<' '<<i;
			cout<<" 0";
		}
		return 0;
	}
	if(a==2){
		if(n%4==0){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<"0 "<<b-1;
			for(i=1;i<b-1;i++)cout<<' '<<i;
		}
		if(n%4==1){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<1;
			for(i=1;i<b;i++)cout<<' '<<i;
		}
		if(n%4==2){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<0;
			for(i=b-2;i;i--)cout<<' '<<i;
			cout<<' '<<b-1;
		}
		if(n%4==3){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<"1 1";
			for(i=b-1;i>1;i--)cout<<' '<<i;
		}
		return 0;
	}
	if(a==3){
		if(n%4==1){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<"1 1";
			for(i=b-1;i>1;i--)cout<<' '<<i;
		}
		if(n%4==3){
			for(i=n-b;i--;)cout<<"0 ";
			cout<<1;
			for(i=1;i<b;i++)cout<<' '<<i;
		}
		if(n&1)return 0;
	}
	if(n&1){
		cout<<"2 1";
		for(i=n-b;i--;)cout<<" 3";
		for(i=3;i<b;i++)if(i!=a)cout<<' '<<i;
		cout<<" 0 "<<a;
	}else{
		cout<<1;
		for(i=n-b;i--;)cout<<" 2";
		for(i=2;i<b;i++)if(i!=a)cout<<' '<<i;
		cout<<" 0 "<<a;
	}
}
```
::::

数据不太强，已对拍大量小数据正确。
