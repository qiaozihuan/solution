随一个 `01` 串期望得到交互库返回 $\frac{n}{2}$ 的询问次数约 `39.64` !

```python
def pi(num):
    res = 1
    for i in range(1, num + 1):
        res *= i
    return res
print(1/(pi(1000)/pow(pi(500),2)/pow(2,1000)))
```
或者：
```cpp
#include<bits/stdc++.h>
#define reg register
#define rep(i,a,b) for(reg int i=a;i<=b;++i)
using namespace std;
const int N=1005;
mt19937 rd((unsigned long long)new char);
signed main(){
	int n=1000,ans=0,cnt=0;
	while(1){
		int res=0;++cnt;
		rep(i,1,n)if(rd()%2==1)++res;
		if(res==n/2)++ans;
		cout<<(double)cnt/ans<<'\n';
	}
    return 0;
}
```

现在我们得到了 $a_i$ 枚举相邻的两个数做一次取反，分类讨论：

1. 得到 $\frac{n}{2}$：那么其中一个是对的，另一个是错的。
2. 得到 $0$：那么两个都是是对的或两个都是是错的。

那么我们设第一个是对的，可以解出全部来，同理再设第一个是错的。

最后期望使用次数：$40+n-1+2=n+41$，限制 $n+500$ 包能过了。

```
#include<bits/stdc++.h>
#define pb push_back
#define reg register
#define rep(i,a,b) for(reg int i=a;i<=b;++i)
#define drep(i,a,b) for(reg int i=a;i>=b;--i)
using namespace std;
const int N=1005;
mt19937 rd((unsigned long long)new char);
int n;
bool a[N],col[N];
signed main(){
	// ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	while(1){
		rep(i,1,n)a[i]=rd()%2,cout<<a[i];
		cout<<endl;
		int op;cin>>op;
		if(op==n)return 0;
		if(op==n/2)break;
	}
	// a[1]=0,a[2]=1,a[3]=1,a[4]=0;

	col[1]=0;
	rep(i,1,n-1){
		rep(j,1,n){
			if(j==i||j==i+1)cout<<(a[j]^1);
			else cout<<a[j];
		}
		cout<<endl;
		int op;cin>>op;
		if(op==0)col[i+1]=col[i];
		else col[i+1]=col[i]^1;
	}
	int op;
	rep(i,1,n){
		if(col[i])cout<<(a[i]^1);
		else cout<<a[i];
	}
	cout<<endl;
	cin>>op;
	if(op==n)return 0;
	rep(i,1,n){
		if(!col[i])cout<<(a[i]^1);
		else cout<<a[i];
	}
	cout<<endl;
	cin>>op;
	if(op==n)return 0;
    return 0;
}

```
