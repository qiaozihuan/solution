这题的第一个操作直接用树状数组加差分就行了。

关于第二个操作我们要把差分数组推回原数串需要用前缀和取模，但是取模可能出现“溢出”的现象。

我们发现当“溢出”时前缀和就会少 $p$ 所以我们维护一下差分数组的前缀和取模相减就可以了。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,p;
int c[100010],a[100010];
void add(int x,int y){
	for(a[x]=(a[x]+y)%p;x<=n;x+=x&(-x)){//差分数组取模 
		c[x]+=y;
	}
}
int summ(int x){ 
	int sum=0;
	for(;x>0;x-=x&(-x)){
		sum+=c[x];
	}
	return sum;
}
signed main(){
	cin>>n>>m>>p;
	int la=0;
	for(int i=1;i<=n;i++){//差分构造 
		int x;
		cin>>x;
		add(i,(x-la+p)%p);
		la=x;
	}
	while(m--){
		int op;
		int l,r;
		cin>>op>>l>>r;
		if(op==1){
			int x;
			cin>>x;
			x%=p;
			if(a[l]+x>=p)add(l,x-p);//判断是否溢出 
			else add(l,x);
			if(a[r+1]>=x) add(r+1,-x);
			else add(r+1,p-x);
		}
		if(op==2){
			cout<<summ(r)/p-summ(l)/p<<endl; 
		}
	}
	return 0;
} 
```
