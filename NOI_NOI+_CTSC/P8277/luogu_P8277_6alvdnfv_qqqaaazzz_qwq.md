呜呜，看不懂题解的证明。

于是搬运一下官方题解。

有一个想法是贪心，但是因为问题不弱于求 LIS，所以是错误的。

真的吗？

考虑这样：每次找到 $s$ 串里面极长的一段 `L` 或者 `R`，然后用求 LIS 的方法找一个结束位置最靠前的地方，然后接着贪心。

这样就是对的啦。

求 LIS 的时候以谁开头是不重要的，因为可以调整。

比如 $p$ 等于 $[1,2,5,4,3]$，$s$ 等于 `UDDD`，好像贪心会先拿走 $[1,2]$，然后就走不动了。

不过我们不必以 $2$ 开头，在后面找到序列 $[5,4,3]$，和 $[1,2]$ 拼在一起得到 $[1,2,5,4,3]$，再把 $2$ 删掉，就又变成正确的 $[1,5,4,3]$ 了。还有点反悔贪心的感觉。

代码：

```cpp
#include <bits/stdc++.h>
#define FAST ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
using namespace std;
int n;
int a[500010];
int t[500010];
char s[500010];
int f[500010];
vector<int>vis;

void add(int x,int c){
	while(x<=n){
		vis.push_back(x);
		t[x]=max(t[x],c);
		x+=(x&-x);
	}
}
int query(int x){
	int res=0;
	while(x){
		res=max(res,t[x]);
		x-=(x&-x);
	}
	return res;
}
void clear(){
	for(auto i : vis)t[i]=0;
	vis.clear();
}
int run(int cur,int len,int op,int bef){
//	cout<<cur<<" "<<len<<" "<<op<<" "<<bef<<"\n";
	clear();
	for(int i=cur;i<=n;i++){
		int my=(op=='U'?a[i]:n-a[i]+1);
		int tuu=query(my)+1;
		if(tuu>=len){
			return i;
		}
		add(my,tuu);
	}
	//结束了。
//	for(int i=1;i<=n;i++)cout<<t[i]<<" ";
	cout<<bef+query(n)-1<<"\n";
	exit(0);
}

signed main()
{
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n-1;i++)cin>>s[i];
	int cur=1,lst=0;
	for(int i=1;i<=n;i++){
		if(s[i]!=s[i+1]){
			cur=run(cur,i-lst+1,s[i],lst);
			lst=i;
		}
	}
	cout<<n-1<<"\n";
	return 0;
}
```
