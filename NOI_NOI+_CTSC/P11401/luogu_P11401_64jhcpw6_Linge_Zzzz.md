# Sol

首先注意到题面里的“每个子串出现的右端点”，不难想到这就是 SAM 的 $\text{endpos}$ 集合，所以先对串 $s$ 建出 SAM 再说。

我们要维护 $\text{endpos}$ 相关的信息，不妨把问题放到 Parent Tree 上考虑。不难想到用 set 启发式合并维护前缀最大值的位置以及值。

时间复杂度 $O(n\log^2n)$。

# Code

忘写启发式合并卡常 INF 年，写完直接最优解。

```cpp
#include <bits/stdc++.h>
using namespace std;
//#define int long long
typedef pair<int,int> pii;
#define fi first
#define se second
#define mp make_pair
#define pb push_back
const int N=2e5+10,INF=0x3f3f3f3f,mod=1e9+7;
int n,a[N],ans[N];
set<pii> st[N];
char s[N];
struct node{
	int len,link;
	int e[26];
}t[N];
int tot,lst;
void init(){
	t[0].link=-1;
}
void extend(int c){
	int np=++tot;
	t[np].len=t[lst].len+1;
	st[np].insert(make_pair(t[np].len,a[t[np].len]));
	int p=lst;
	while(p!=-1&&!t[p].e[c]){
		t[p].e[c]=np;
		p=t[p].link;
	}
	if(p==-1){
		t[np].link=0;
	}else{
		int q=t[p].e[c];
		if(t[q].len==t[p].len+1){
			t[np].link=q;
		}else{
			int nq=++tot;
			t[nq]=t[q];
			t[nq].len=t[p].len+1;
			while(p!=-1&&t[p].e[c]==q){
				t[p].e[c]=nq;
				p=t[p].link;
			}
			t[np].link=t[q].link=nq;
		}
	}
	lst=np;
}
struct edge{
	int v,nxt;
}e[N];
int head[N],cnt=2;
void add(int u,int v){
	e[cnt].v=v;
	e[cnt].nxt=head[u];
	head[u]=cnt++;
}
void merge(set<pii> &x,set<pii> &y){
	if(x.size()<y.size()){
		merge(y,x);
		x.swap(y);
		return;
	}
	for(pii k:y){
		set<pii>::iterator it=x.upper_bound(k);
		if(it!=x.begin()&&prev(it)->second>=k.second)continue;
		while(it!=x.end()&&it->second<=k.second){
			set<pii>::iterator tmp=it;
			it++;
			x.erase(tmp);
		}
		x.insert(k);
	}
}
void dfs(int u){
	for(int i=head[u];i;i=e[i].nxt){
		dfs(e[i].v);
		if(!u)continue;
		merge(st[u],st[e[i].v]);
	}
	if(u){
		int l=t[t[u].link].len+1;
		int r=t[u].len;
		int k=st[u].size();
		ans[l]+=k,ans[r+1]-=k;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>(s+1);
	n=strlen(s+1);
	for(int i=1;i<=n;i++)cin>>a[i];
	init();
	for(int i=1;i<=n;i++)extend(s[i]-'a');
	for(int i=1;i<=tot;i++)add(t[i].link,i);
	dfs(0);
	for(int i=1;i<=n;i++)ans[i]+=ans[i-1];
	for(int i=1;i<=n;i++)cout<<ans[i]<<' ';
	return 0;
}
```
