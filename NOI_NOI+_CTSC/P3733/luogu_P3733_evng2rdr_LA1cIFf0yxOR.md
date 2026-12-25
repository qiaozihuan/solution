[Problem link](https://www.luogu.com.cn/problem/P3733)

查询的内容相当于从 $1$ 出发，走若干个环并回到自己能得到的最大异或和。

随便找一棵生成树，假设从根到点 $i$ 的边权异或和为 $d_i$，一条非树边 $(x,y,z)$ 对应的最小的环的异或和为 $d_x\oplus d_y\oplus z$，原因显然。

容易发现任意包含多条非树边的大环都可以由它们异或而成（多余部分被异或掉了）。因此考虑没一条边造成的影响。

接下来是很经典的线段树分治部分。把操作当成是有若干条非树边（最初给出的图里的也要算入）分别出现在一段连续区间的时间内，时间为 $0\sim q$。

用一个 vector 存储每个节点对应区间上所包含的边，之后对整个树进行 dfs。

每到达一个节点就向线性基中加入其异或和。搜到叶子节点就输出答案。离开节点时撤销所有添加的异或和。

可撤销的线性基很好实现。用数组记录每一次向线性基添加的值所在位置，撤销的时候把最后若干次修改位置的值重新赋值为 0 即可。

题目用的奇怪的二进制用 bitset 即可。

**线性基撤销的时候一定只撤销插入成功的次数！！！WA 50 调了一晚上……**

```cpp
//本题含量：
//OI 1%
//大便 99%
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<int,ll> pil;
#define fi first
#define se second
const ll mod=0;
const int N=100005;
ll gcd(ll a,ll b){return b?gcd(b,a%b):a;}
void NO(){cout<<"NO\n";}
void YES(){cout<<"YES\n";}
void init(){}
mt19937 rnd((unsigned long long)new char);
#define bin bitset<1000>
void print(bin x){// bitset 输出
	bool f=1;
	for(int i=999;~i;i--)if(x[i]||!f)cout<<char('0'+x[i]),f=0;
	if(f)cout<<0;
	cout<<'\n';
}
struct three{int x,y;bin z;};

int n,m,q;
vector<three>G,V;
vector<pair<int,bin>>v[505];
int f[505];
int zx(int x){return x==f[x]?x:f[x]=zx(f[x]);}
void gettree(){// 找一个生成树
	for(auto i:G){
		int z1=zx(i.x),z2=zx(i.y);
		if(z1==z2){
			V.push_back(i);
			continue;
		}
		f[z1]=z2;
		v[i.x].push_back({i.y,i.z});
		v[i.y].push_back({i.x,i.z});
	}
}
bin d[505];
void dfs(int now,int fa,bin val){// 计算 d[i]
	for(auto [i,vv]:v[now]){
		if(i==fa)continue;
		dfs(i,now,d[i]=(val^vv));
	}
}

int lstchg[1005],cnt;
bin p[1005];
int ins(bin x){// 插入线性基，注意一定要只算插入成功的
	for(int i=999;~i;i--){
		if(!x[i])continue;
		if(p[i].count()==0){p[i]=x;lstchg[++cnt]=i;return 1;}
		x=x^p[i];
	}
	return 0;
}
void back(){p[lstchg[cnt--]]=0;}// 直接清空上一次修改的位置
bin calc(){bin ans;for(int i=999;~i;i--)if(!ans[i])ans^=p[i];return ans;}// 计算最大值

int st[1005],ed[1005],s2b[1005],CNT;
three val[1005];

vector<three>a[4015];
#define ls (p<<1)
#define rs (p<<1|1)
#define mid (l+r>>1)
void put(int p,int l,int r,int L,int R,three val){
	if(l>=L&&r<=R){
		a[p].push_back(val);
		return;
	}
	if(L<=mid)put(ls,l,mid,L,R,val);
	if(R>mid)put(rs,mid+1,r,L,R,val);
}
void calc(int p,int l,int r){
	int sum=0;
	for(auto i:a[p])sum+=ins(d[i.x]^d[i.y]^i.z);
	l==r?(l<=q+1)&&(print(calc()),1):(calc(ls,l,mid),calc(rs,mid+1,r),1);
	while(sum--)back();
}
void solve(){
	// freopen(".in","r",stdin);freopen(".out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	//your code down
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		int x,y;string s;
		cin>>x>>y>>s;
		bin z(s);
		G.push_back({x,y,z});
	}
	for(int i=1;i<=n;i++)f[i]=i;
	gettree();
	dfs(1,1,bin("0"));
	for(int i=1;i<=q;i++){
		string s,tmp;
		int k,x,y;
		cin>>s;
		if(s=="Add"){
			cin>>x>>y>>tmp;
			bin z(tmp);
			val[i]={x,y,z};
			st[i]=s2b[++CNT]=i;
		}
		if(s=="Cancel"){
			cin>>k;
			int bef=s2b[k];
			ed[bef]=i-1;
		}
		if(s=="Change"){// 这里的实现细节比较乱，st 和 ed 是每一条边出现的两端，s2b 是从 Add 编号变为所有操作编号，val 是这条边的值
			cin>>k>>tmp;
			bin z(tmp);
			int bef=s2b[k];
			ed[bef]=i-1;
			three v=val[bef];
			st[i]=i,s2b[k]=i;
			v.z=z,val[i]=v;
		}
	}
	for(int i=1;i<=q;i++) if(st[i]&&!ed[i]) ed[i]=q+1;
	for(int i=1;i<=q;i++){
		if(st[i]){
			st[i]++;ed[i]++;// 把 0~q+1 整体右移一个
			put(1,1,q+2,st[i],ed[i],val[i]);
		}
	}
	for(auto i:V) put(1,1,q+2,1,q+2,i);
	calc(1,1,q+2);
}

int main(){init();int T;for(T=1;T--;)solve();return 0;}
```
