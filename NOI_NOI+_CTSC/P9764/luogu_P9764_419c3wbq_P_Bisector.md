# Part 1 $\max\{m_i\}>1$ 

这部分是好做的。换言之我们确定了节点之间的距离。设距离为 $d$，绳子左端到左端节点距离为 $p_i$，右端到右端节点的距离为 $s_i$。

我们令状态 $x$ 表示当前绳子的末端距离上一个节点长度为 $x$。那么我们只能在后面添加 $p_i=d-x$ 的绳子并且转移到状态 $s_i$。我们可以从任意状态开始到任意状态结束。直接欧拉路径即可。

# Part 2 $m_i=1$

对于绳子的拼接相当于将 $p_i$ 和 $s_i$ 拼接，使得每一段拼接后的长度相等，并且不能自己拼接自己，可以有一段例外。把成功拼接的这一部分拉出来，会发现 $p_i$ 中最小的一定和 $s_i$ 中最大的拼接。考虑到还有一个 $p_i$ 和一个 $s_i$ 被浪费，直接找出最小的两个 $p_i$ 和最大的两个 $s_i$，钦定 $d$ 为这四种情况即可。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define B7 __int128
#define pb push_back
#define PLL pair<int,int>
#define U6 unsigned long long
#define f first
#define s second
#define Qin ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
#define mpr make_pair
using namespace std;void solve();void init();
void file(string s){freopen((s+".in").c_str(),"r",stdin);freopen((s+".out").c_str(),"w",stdout);}
int main(){Qin;init();int t,M=0;M?(cin>>t,0):t=1;while(t--)solve();return 0;}
#define int long long
const int inf=1e18,N_=100050,mod=998244353,P=1e9+7,N=2e5+50,N2=5050;
void init(){
	#ifdef ONLINE_JUDGE
	file("rope");
	#endif
}
int key,n;
int pre[N],suf[N];
struct pq{
	int SZ;
	priority_queue<int>q;
	pq(int SZ){for(int i=1;i<=SZ;i++)q.push(-inf);}
	void insert(int x){q.push(x);}//if(q.size()>SZ)q.pop();}
	map<int,int>mp;
	int operator[](int x){
		if(mp.count(x))return mp[x];
		stack<int>st;
		for(int i=1;i<x;i++)st.push(q.top()),q.pop();
		int tmp=q.top();
		for(int i=1;i<x;i++)q.push(st.top()),st.pop();
		return mp[x]=tmp;
	}
}q1(3),q2(3);
struct edge{int u,v;}E[N];
map<int,int>mp;
vector<int>v[N];
stack<int>st;
int d[N],now[N];
void dfs(int x){
	for(int i=now[x];i<v[x].size();i=now[x]){
		now[x]=i+1;
		dfs(E[v[x][i]].v);
		st.push(v[x][i]);
	}
}
void subsolve(int m){
	mp.clear();
	for(int i=1;i<=n;i++)E[i]={m-pre[i],suf[i]},mp[E[i].u]=i*2,mp[E[i].v]=i*2-1,d[i*2]=d[i*2-1]=0;
	for(int i=1;i<=n;i++)E[i].u=mp[E[i].u],E[i].v=mp[E[i].v],d[E[i].u]++,d[E[i].v]--;
	int sum=0,pos=n*2-1;
	for(int i=1;i<=2*n;i++)sum+=max(d[i],-d[i]),pos=((d[i]>0)?i:pos);
	if(sum>2)return;
	while(st.size())st.pop();
	for(int i=1;i<=n*2;i++)v[i].clear(),now[i]=0;
	for(int i=1;i<=n;i++)v[E[i].u].pb(i);
	// cout<<"#"<<mp[2]<<" "<<pos<<endl;
	dfs(pos);
	if(st.size()==n){
		cout<<"Yes\n";
		while(st.size())cout<<st.top()<<" ",st.pop();
		exit(0);
	}
	// cout<<m<<"!=n\n";
}
void solve(){
	cin>>n;
	for(int i=1,m,s,tmp;i<=n;i++){
		cin>>m>>s;
		if(m==1)cin>>pre[i],suf[i]=s-pre[i];
		else{
			vector<int>v;
			for(int i=0;i<m;i++){
				cin>>tmp,v.pb(tmp);
				if(i){if(!key)key=v[i]-v[i-1];else if(key!=v[i]-v[i-1])key=-1;}
			}
			pre[i]=v[0],suf[i]=s-v.back();
		}
		if(key==-1)return cout<<"No",void();
		q1.insert(pre[i]),q2.insert(-suf[i]);
	}
	if(key){
		subsolve(key),cout<<"No";
	}else{
		subsolve(q1[1]-q2[1]),
		subsolve(q1[1]-q2[2]),
		subsolve(q1[2]-q2[1]),
		subsolve(q1[2]-q2[2]),
		cout<<"No";
	}
}
```
::::
