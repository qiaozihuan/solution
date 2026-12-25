模拟赛题，考场打的搜子只有 87pts，考后我钦定自己是傻子。

我们可以直接尝试枚举最大质因子来做这个题，对于每个最大质因子都搜索出 $K$ 个最大的伪光滑数。

每次用优先队列 BFS 搜出所有答案，卡了下常数，你就可能会写出和我一样的代码，时间复杂度 $O(PK\log n\log K)$，完全卡不满，有 87 分。

$P$ 为 $[2,127]$ 的质数个数。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,k;
int P[40],T,MX;
inline bool isprime(int x){
	if(x==1) return 0;
	for(int i=2;i*i<=x;i++) if(x%i==0) return 0;
	return 1;
} 
int ans[800010],_O_v_O_,phg[1600010],PPP;
int q[800010],T_T;
inline void bfs(int x,int num){
	priority_queue<pair<int,int> >q;
	int mul=1;
	for(int i=1;i<MX;i++) mul*=num;
	q.push({mul,x-1});
	while(!q.empty()){
		int u=q.top().first,t=q.top().second;
		q.pop();
		if(T_T>=k) return;
		if(t==-1){
			::q[++T_T]=u*num;
			continue;
		}
		if(u%num==0 && u*P[t]>=ans[k]) q.push({u/num*P[t],t});
		q.push({u,t-1});
	}
}
signed main() {
	cin>>n>>k;
	for(int i=2;i<=127;i++) if(isprime(i)) P[++T]=i; 
	P[0]=1;
	for(int i=T;i>=1;i--){
		int p=P[i];
		MX=T_T=PPP=0;
		__int128 mul=1;
		while(mul*p<=n) MX++,mul*=p;
		bfs(i,p);
		int o=1,t=1;
		while(o<=_O_v_O_ && t<=T_T && PPP<k)
			if(ans[o]>q[t]) phg[++PPP]=ans[o++];
			else phg[++PPP]=q[t++];
		while(o<=_O_v_O_ && PPP<k) phg[++PPP]=ans[o++];
		while(t<=T_T && PPP<k) phg[++PPP]=q[t++];
		for(int i=1;i<=PPP;i++) ans[i]=phg[i];
		_O_v_O_=PPP;
	}
	cout<<ans[k]; 
	return 0;
}
```

然后正解就是你发现其实不用搜 $P$ 次，你可以直接把 $P$ 个最初状态直接丢进堆里，一次搜索就行了。

时间复杂度 $O(K\log N\log K)$，卡不满。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,k;
int P[40],T,MX;
inline bool isprime(int x){
	if(x==1) return 0;
	for(int i=2;i*i<=x;i++) if(x%i==0) return 0;
	return 1;
} 
int ans[800010],T_T;
priority_queue<pair<int,pair<int,int> > >q;
signed main() {
	cin>>n>>k;
	for(int i=2;i<=127;i++) if(isprime(i)) P[++T]=i; 
	P[0]=1;
	for(int i=T;i>=1;i--){
		int p=P[i];
		MX=0;
		__int128 mul=1;
		while(mul*p<=n) MX++,mul*=p;
		q.push({mul,{i-1,p}});
	}
	while(!q.empty()){
		int u=q.top().first,t=q.top().second.first,num=q.top().second.second;
		q.pop();
		if(T_T>=k) break;
		if(t==-1){
			::ans[++T_T]=u;
			continue;
		}
		if((u/num)%num==0) q.push({u/num*P[t],{t,num}});
		q.push({u,{t-1,num}});
	}
	cout<<ans[k];
	return 0;
}
```
