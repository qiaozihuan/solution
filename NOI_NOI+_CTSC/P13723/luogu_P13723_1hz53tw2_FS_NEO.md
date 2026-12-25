题目要求我们快速判断是否 $\forall (u,v) , cnt_u = cnt_v$，其中 $cnt_x$ 表示模式串 $x$ 出现次数。

问题是询问次数很多，约束也很多，不能挨个判断。注意到约束要全部满足，于是有一个套路就是给每个约束随机赋值，对于每个约束，权值为 $0$ 时满足，则总权值为 $0$ 时大概率所有约束都满足。

于是定义约束 $i$ 的系数为 $a_i$，对于其约束的两个点 $u,v$，给一个点权值加 $a_i$，一个点权值减 $a_i$。匹配串能匹配上哪些点，就加上哪些点权。每次加的显然是当前点到 fail 树根的链上权值和，预处理即可。

```cpp
/*

		2026.2.4

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
typedef pair<int,int>P;
const int MAXN=2000005,mod=99999997;
struct node{
	int son[35],fail;
}tr[MAXN];
int n,m,k,a[MAXN];unsigned long long b[MAXN];
int cnt,ed[MAXN];
void add(string t,int id){
	int x=0;
	for(int i=0;i<t.size();i++){
		int c=(t[i]==' '?26:t[i]-'a');
		if(!tr[x].son[c])tr[x].son[c]=++cnt;
		x=tr[x].son[c];
	}
	ed[id]=x;
}
void build(){
	queue<int>q;
	for(int i=0;i<=26;i++)if(tr[0].son[i])q.push(tr[0].son[i]);
	while(!q.empty()){
		int x=q.front();q.pop();
		b[x]+=b[tr[x].fail];
		for(int i=0;i<=26;i++){
			if(tr[x].son[i])tr[tr[x].son[i]].fail=tr[tr[x].fail].son[i],q.push(tr[x].son[i]);
			else tr[x].son[i]=tr[tr[x].fail].son[i];
		}
	}
}
string t;
signed main(){
	cin>>n>>m>>k;getline(cin,t);
	for(int i=1;i<=n;i++)getline(cin,t),add(t,i);
	for(int i=1,u,v;i<=m;i++)cin>>u>>v,a[i]=rand(),b[ed[u]]-=a[i],b[ed[v]]+=a[i];
	build();getline(cin,t);
	while(k--){
		getline(cin,t);
		unsigned long long ans=0;int x=0;
		for(int i=0;i<t.size();i++){
			int c=(t[i]==' '?26:t[i]-'a');
			x=tr[x].son[c];
			ans+=b[x];
		}
		if(ans==0)cout<<"yes\n";
		else cout<<"no\n";
	}
	return 0;
}
```
