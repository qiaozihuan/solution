题意已经很简洁了不再赘述。

仍然记得这道题在国庆时放在模考里，~~然后我就被这道题切了~~。

思路：

设选的糖果为 $1$，未选的为 $0$，那么进行一些选择后的物品序列一定形如若干 $1010 \dots 0101$，其间有若干个 $0$。用 $[l,r]$ 表示区间 $[l,r]$ 的选择方案为 $1010 \dots 0101$。

维护一个大根堆，里面是所有可以选择的 $[l,r]$，取出堆顶，然后将 $l-1$ 和 $r+1$ 标记表示已选择，并放回一个反悔操作 $[l-1,r+1]$。如果取出的 $[l,r]$ 选择了，那么就一直取，直到取到合法的。

用链表和优先队列维护即可。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=2e5+5;
long long a[N];
int n;
bool vis[N];
struct node{
	int pre,nxt;
	int id;
	long long val;
	bool operator<(const node x)const{
		return val<x.val;
	}
}ns[N];
const long long INF=0x3f3f3f3f3f3f3f3f;
int main(){
	IOS;
	cin>>n;
	for(int i=1;i<=n;++i)cin>>a[i];
	priority_queue<node>q;
	ns[0].val=ns[n+1].val=-INF;
	ns[0].id=0;ns[n+1].id=n+1;
	ns[0].pre=-1;ns[0].nxt=1;
	ns[n+1].pre=n;ns[n+1].nxt=-1;
	for(int i=1;i<=n;++i){
		ns[i].pre=i-1;
		ns[i].nxt=i+1;
		ns[i].val=a[i];
		ns[i].id=i;
	}
	for(int i=0;i<=n+1;++i)q.push(ns[i]);
	long long res=0;
	for(int i=1;i<=(n+1)/2;++i){
		while(!q.empty()){
			int x=q.top().id;q.pop();
			if(vis[x])continue;
			res+=ns[x].val;
			ns[x].val=-ns[x].val;
			if(ns[x].pre>=0){
				ns[x].val+=ns[ns[x].pre].val;
				vis[ns[x].pre]=true;
				ns[x].pre=ns[ns[x].pre].pre;
			}
			if(ns[x].nxt>=0){
				ns[x].val+=ns[ns[x].nxt].val;
				vis[ns[x].nxt]=true;
				ns[x].nxt=ns[ns[x].nxt].nxt;
			}
			if(ns[x].pre>=0)ns[ns[x].pre].nxt=x;
			if(ns[x].nxt>=0)ns[ns[x].nxt].pre=x;
			q.push(ns[x]);
			break;
		}
		cout<<res<<endl;
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/252096821)。
