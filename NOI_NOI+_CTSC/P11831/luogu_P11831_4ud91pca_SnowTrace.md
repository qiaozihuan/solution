谨以此题解纪念我死去的 JSOI。

-----

娱乐做法，建议大家别学我。

首先我们考虑没有修改操作怎么做，就是你需要维护 $a$  某个值域区间的 bitset，把这个 bitset 和原本的连通性 bitset 与起来。因为 $b$ 序列不变，所以我们把点按照 $b$ 的大小重排，每次找到第一个非 0 数即可。

那么怎么维护一个区间的信息呢？可以使用分块 st 表。具体来说，我们把序列分成 $B$ 个块，对于散块暴力查询，对于块间的信息用 st 表预处理（也就是处理 $\dfrac{n}{B}$ 个块的信息组成的 st 表）。取 $B = \omega$，复杂度就是 $O(\dfrac{n^2}{\omega})$ 的。

接下来考虑带修改 $b$ 应该怎么做。可以想到值域分块，也就是我们只需要查出答案在哪个范围内，然后在这个范围内一一枚举。具体来说，假设我们要判断有没有答案在 $[L,R]$ 区间内，我们可以把曾经存在一个时刻值在这个区间内的 $b_i$ 全部拿出来，离散化一下，我们就只需要考虑这一部分点的可达性，但是这样的点的数量不确定，所以需要写一个支持动态长度的 bitset。

值域分块分成 $C$ 块，取 $C = \omega$，时间复杂度仍然是 $O(\frac{n^2}{\omega})$ 的。

接下来考虑带修改 $a$ 应该怎么做，实际上我们对 st 表做定期重构就可以，根据上面的分析，重构一次 st 的复杂度应当小于 $O(\dfrac{n}{C})$。重构 $\omega$ 次，时间复杂度还是 $O(\frac{n^2}{\omega})$。

实际上写出来在一个值域块内的点非常多，感觉其实有 100 倍常数，但是云斗和洛谷都过了，感觉 CCF 数据有概率过不去 $n = 10^5$。

代码写的特别丑陋。

upd on 3.7：这份代码在洛谷上不能通过，但是感觉 CCF 机子应该可以通过。

**一个最好的优化方式是把上面的所有东西去掉，只留下对 $b$ 值域分块那一部分，就可以随便过题了。**

笑话。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long

struct BIT{
	int sz = 0;vector<ull>p;
	bool check(){for(int i  =0;i<sz;i++)if(p[i])return 1;return 0;}
	void init(int cnt){
		sz = (cnt+63)/64;
		p.resize(sz,0);
	}
	void clear(){
		sz  =0;
		p.clear();
		p.shrink_to_fit();
	}
	void Set(){for(int i =0;i<sz;i++)p[i] = -1;return;}
	inline bool find(int pos){
		int be = pos/64,c = pos&63;
		return p[be]>>c&1;
	}
	inline void modify(int pos){
		int be = pos/64,c = pos&63;
	//	cout <<sz << " " << p.size()<< endl;
	//	cout << " " << be<< " " << c << endl;
		p[be]^=1ull<<c;
	}
	inline void change1(int pos){
		int be = pos/64,c = pos&63;
		p[be]|=1ull<<c;
	}
	inline void change0(int pos){
		change1(pos),modify(pos);
	}
	inline int query(int pos){
		int be = pos/64,c = pos&63;
		return p[be]>>c&1;
	}
};
BIT operator&(const BIT& a,const BIT& b){
	BIT c;c.sz = a.sz;c.p.resize(c.sz);
	for(int i  =0;i<c.sz;i++)c.p[i] = a.p[i]&b.p[i];
	return c;
}
BIT operator|(const BIT& a,const BIT& b){
	BIT c;c.sz = a.sz;c.p.resize(c.sz);
	for(int i  =0;i<c.sz;i++)c.p[i] = a.p[i]|b.p[i];
	return c;
}
void operator|=(BIT& a,const BIT& b){for(int i = 0;i<a.sz;i++)a.p[i]|=b.p[i];}
int n,m,q;
int ll[10005],rr[10005],be[100005];
int pos[100005];
int ans[100005];
vector<int>S;
vector<int>p[100005];
int tp[100005],x[100005],y[100005],ql[100005],qr[100005];
int A[100005],B[100005];
int a[100005],b[100005],pp[100005],pa[100005];
BIT to[100005];
BIT st[1005][10];
int len = 0,cc = 0;
vector<int>SS;
void init(){
	len = SS.size()/512+1;cc = SS.size()/len;
	for(int i = 1;i<=cc;i++)ll[i] = (i-1)*len,rr[i] = i*len-1;rr[cc] = SS.size()-1;
	for(int i = 1;i<=cc;i++)for(int j = ll[i];j<=rr[i];j++)be[j] = i;
	for(int i = 0;i<=8;i++)for(int j = 1;j<=cc;j++)st[j][i].clear(),st[j][i].init(S.size());
	for(int i = 1;i<=cc;i++){
		for(int j = ll[i];j<=rr[i];j++){
			if(pos[pa[SS[j]]]!=-1)st[i][0].modify(pos[pa[SS[j]]]);
		}
	}
	for(int i = 1;i<=8;i++){
		for(int j = 1;j+(1<<i)-1<=cc;j++){
			st[j][i] = st[j][i-1]|st[j+(1<<i-1)][i-1];
		}
	}
}
void dfs(){
	for(int i = 1;i<=n;i++)to[i].clear();
	for(int i = 1;i<=n;i++)to[i].init(S.size());
	for(int i = n;i>=1;i--)if(pos[i]!=-1)to[i].modify(pos[i]);
	for(int i = n;i>=1;i--)for(auto x:p[i])to[i]|=to[x];
}
bool in(int l,int r,int x){return (l<=x and x<=r);}
int ss[100005],lh = 0;
int okk[100005];
void work(int l,int r){
	S.clear();SS.clear();
	for(int i = 1;i<=n;i++)b[i] = B[i];
	for(int i = 1;i<=n;i++)pos[i] = -1;
	for(int i = 1;i<=n;i++)if(l<=b[i] and b[i]<=r)S.push_back(i);
	for(int i = 1;i<=q;i++){
		if(tp[i] == 2){
			swap(b[x[i]],b[y[i]]);
			if(l<=b[x[i]] and b[x[i]]<=r)S.push_back(x[i]);
			if(l<=b[y[i]] and b[y[i]]<=r)S.push_back(y[i]);
		}
	}

	for(int i = 1;i<=n;i++)a[i] = A[i],b[i] = B[i],pp[b[i]] = i,pa[a[i]] = i;
	sort(S.begin(),S.end());S.erase(unique(S.begin(),S.end()),S.end());
	for(int i = 0;i<S.size();i++)pos[S[i]] = i;
	for(int i = 1;i<=n;i++)if(in(l,r,b[i]))SS.push_back(a[i]);
	for(int i = 1;i<=q;i++){
		if(tp[i] == 1){
			if(pos[x[i]]!=-1 or pos[y[i]]!=-1)SS.push_back(a[x[i]]),SS.push_back(a[y[i]]);
			swap(a[x[i]],a[y[i]]);
		}
		if(tp[i] == 2){
			swap(b[x[i]],b[y[i]]);
		}
	}
	for(int i = 1;i<=n;i++)a[i] = A[i],b[i] = B[i],pp[b[i]] = i,pa[a[i]] = i;
	for(int i = 1;i<=n;i++)SS.push_back(i);
	sort(SS.begin(),SS.end());SS.erase(unique(SS.begin(),SS.end()),SS.end());
	dfs();
	BIT ns,xx,nA;
	nA.init(S.size());
	nA.Set();
	ns.init(S.size());
	init();
	lh = 0;
	for(int i = 1;i<=n;i++)if(in(l,r,b[i]))ns.modify(pos[i]);
	int tt = q/100+1,cc = 0;
	for(int i = 1;i<=q;i++){
		if(tp[i] == 1){
			swap(a[x[i]],a[y[i]]);
			pa[a[x[i]]] = x[i],pa[a[y[i]]] = y[i];
			if(pos[x[i]] == -1 and pos[y[i]] == -1)continue;
			if(pos[x[i]]!=-1)nA.change0(pos[x[i]]),ss[++lh] = x[i];
			if(pos[y[i]]!=-1)nA.change0(pos[y[i]]),ss[++lh] = y[i];
			if((++cc)%tt == 0)init(),nA.Set(),lh = 0;	
		}else if(tp[i] == 2){
			if(in(l,r,b[x[i]])^in(l,r,b[y[i]])){
				ns.modify(pos[x[i]]);
				ns.modify(pos[y[i]]);
			}
			swap(b[x[i]],b[y[i]]);
			pp[b[x[i]]] = x[i],pp[b[y[i]]] = y[i];
		}else{
			if(ans[i])continue;
			int ok = 0;
			int L = lower_bound(SS.begin(),SS.end(),ql[i])-SS.begin();
			int R = upper_bound(SS.begin(),SS.end(),qr[i])-SS.begin()-1;
		//	cout << " " << L<<"  " <<R<< "  " << ql[i] << " " << qr[i] << endl;
			if(L<=R){
				if(be[L] == be[R]){
					for(int j = L;j<=R;j++){
						if(in(l,r,b[pa[SS[j]]]) and to[x[i]].find(pos[pa[SS[j]]])){
							ok = 1;
							break;
						}
					}
				}else{
					for(int j = 1;j<=lh;j++)if(in(l,r,b[ss[j]]) and in(ql[i],qr[i],a[ss[j]]) and to[x[i]].find(pos[ss[j]])){ok = 1;break;}
					for(int j = L;j<=rr[be[L]];j++)if(in(l,r,b[pa[SS[j]]]) and to[x[i]].find(pos[pa[SS[j]]])){ok = 1;break;}
					for(int j = ll[be[R]];j<=R;j++)if(in(l,r,b[pa[SS[j]]]) and to[x[i]].find(pos[pa[SS[j]]])){ok = 1;break;}
					++be[L],--be[R];
					if(be[L]<=be[R]){
						int k = __lg(be[R]-be[L]+1);
						xx = st[be[L]][k]|st[be[R]-(1<<k)+1][k];
						if((xx&ns&to[x[i]]&nA).check()){ok = 1;}
					}
					--be[L],++be[R];
				}
			}
			if(ok){
				for(int j = r;j>=l;j--){
					if(in(ql[i],qr[i],a[pp[j]]) and to[x[i]].find(pos[pp[j]])){
						ans[i] = j;
						break;
					}
				}
			}
		}
	}
}
void solve(){
	for(int i = 1;i<=n;i++)p[i].clear();
	for(int i = 1;i<=q;i++)ans[i] = 0;
	cin >> n >> m >> q;
	for(int i = 1;i<=m;i++){
		int a,b;cin >> a >> b;
		p[a].push_back(b);
	}
	for(int i = 1;i<=n;i++)cin >> a[i];
	for(int i = 1;i<=n;i++)cin >> b[i];
	for(int i = 1;i<=q;i++){
		cin >> tp[i];
		if(tp[i] != 3)cin >> x[i] >> y[i];
		else cin >> x[i] >> ql[i] >> qr[i];
	}
	for(int i = 1;i<=n;i++)A[i] = a[i],B[i] = b[i];
	int B = 10,cc = n/B;
	for(int t = B;t>=1;t--)work((t-1)*cc+1,(t == B)?n:t*cc);
	for(int i = 1;i<=q;i++)if(tp[i]==3)cout << ans[i] << "\n";
}
signed main(){
	freopen("recall.in","r",stdin);
	freopen("recall.out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int c,t;cin >> c >> t;//t = 1;
	while(t--)solve();

	return 0;
}
/*

g++ recall.cpp -o qwq -std=c++14 -fsanitize=address,undefined

*/

```
