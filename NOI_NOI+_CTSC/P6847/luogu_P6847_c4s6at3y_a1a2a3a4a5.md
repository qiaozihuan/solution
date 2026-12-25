转成 DP，先来两维——节点、时刻，然后发现只需要满足儿子比父亲的时刻小就可以，所以 DP 式子呼之欲出，发现需要后缀 $\max$ 类东西，可以用[领导集团问题](https://www.luogu.com.cn/problem/P4577)类似做法的线段树合并。  
另一种更好写的写法是改变 DP 含义，由“恰好 $i$ 时刻”改为“前 $i$ 时刻”，简化完式子发现后者是一个定值，这个是线段树合并 $+$ 区间取 $\max$ 的转移式子。

---

区间取 $\max$ 可以用吉如一大佬 2016 年国集论文的写法（维护最小值和次小值）。单次 $O(\log^2 n)$。  
但是本题有简单的写法：由于 $f$ 不降，所以区间取 $\max$ 只会找到一段区间，那么我们只需要维护 $\max、\min$ 帮助找到那个区间就可以了。单次 $O(\log n)$。

---

小问题（线段树合并）：  
1. 线段树合并为了保证复杂度，下传懒标记的时候如果是空节点不要下传。
2. 由于区间取 $\max$ 时我们并未到叶子节点，所以我们在查询时，递归到没儿子的节点即可。而修改时，我们要把当前节点的儿子开了，注意要先下传懒标记后开儿子，不然你先开儿子后再下传懒标记会打乱你刚给你儿子的初始值。

---

下面是含义为“前 $i$ 时刻”，维护 $\max、\min$ 的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int QAQ=1e7+7,inf=2e9;
vector<int> dian[QAQ];
int n,m,k,cnt,ls[QAQ],rs[QAQ],ma[QAQ],mi[QAQ],lan[QAQ];
#define lp ls[p]
#define rp rs[p]
void chang(int p,int c)
{
	if(!p) return ;
	ma[p]+=c,mi[p]+=c,lan[p]+=c;
}
void up(int p)
{
	ma[p]=max(ma[lp],ma[rp]),mi[p]=min(mi[lp],mi[rp]);
}
void down(int p)
{
	if(lan[p]) chang(lp,lan[p]),chang(rp,lan[p]),lan[p]=0;
}
int jia() {return ++cnt,cnt;}
void quma(int &p,int l,int r,int L,int R,int c)
{
	if(mi[p]>=c) return ;
	if(L<=l&&r<=R)
		if(ma[p]<=c)
			return ma[p]=mi[p]=c,lan[p]=0,void();
	int mid=(l+r)>>1;
	down(p);
	if(ma[p]==mi[p])
		ls[p]=jia(),ma[lp]=ma[p],mi[lp]=mi[p],
		rs[p]=jia(),ma[rp]=ma[p],mi[rp]=mi[p];
	if(L<=mid) quma(lp,l,mid,L,R,c);
	if(R>=mid+1) quma(rp,mid+1,r,L,R,c);
	up(p);
}
int hebing(int o1,int o2,int l,int r)
{
	if(!o1) return o2;
	if(!o2) return o1;
	if(ma[o1]==mi[o1]) return chang(o2,ma[o1]),o2;
	if(ma[o2]==mi[o2]) return chang(o1,ma[o2]),o1;
	int mid=(l+r)>>1;
	down(o1),down(o2);
	ls[o1]=hebing(ls[o1],ls[o2],l,mid);
	rs[o1]=hebing(rs[o1],rs[o2],mid+1,r);
	up(o1);
	return o1;
}
int cha(int p,int l,int r,int k)
{
	if(ma[p]==mi[p]) return ma[p];
	int mid=(l+r)>>1;
	down(p);
	if(k<=mid) return cha(lp,l,mid,k);
	else return cha(rp,mid+1,r,k);
}
int gen[QAQ],d[QAQ],w[QAQ];
void dfs(int x)
{
	gen[x]=jia();
	for(int v:dian[x]) dfs(v),gen[x]=hebing(gen[x],gen[v],1,k);
	if(d[x]) quma(gen[x],1,k,d[x],k,w[x]+cha(gen[x],1,k,d[x]));
}
signed main()
{
	cin>>n>>m>>k;
	for(int i=2,p;i<=n;i++) cin>>p,dian[p].push_back(i);
	for(int i=1,v,o1,o2;i<=m;i++) cin>>v>>o1>>o2,d[v]=o1,w[v]=o2;
	dfs(1);
	cout<<ma[gen[1]];
	return 0;
}
```
