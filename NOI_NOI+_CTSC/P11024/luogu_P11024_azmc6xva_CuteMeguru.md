# P11024 [COTS 2020] 定序 题解

## P0. 前言

本文不会着重介绍正解，但我认为 @_2eyks 的题解可供理解学习正解思路。[link](https://www.luogu.com.cn/article/6b6uzhj4)

提醒：我已经提交了加强数据的工单，本文思路仅供参考。[link](https://www.luogu.com.cn/ticket/JTFU778044)

## P1. 开篇

我们的暴力传奇，结束了。

观影链接：[序幕](https://www.luogu.com.cn/discuss/1177300) [第一集](https://www.luogu.com.cn/discuss/1177304) [第二集](https://www.luogu.com.cn/discuss/1177327) [第三集](https://www.luogu.com.cn/discuss/1177380) [终章](https://www.luogu.com.cn/discuss/1177831)

很可惜，受限于实力，我们没有办法继续优化 brute force 的时间复杂度，也无法继续维持思维难度和实现难度的平衡，这一季只能草草收尾。

我和 @CuteLord 是机房第一（唯一）批开始研究本题 $\Omicron (m^2\log_2n)$ 及更劣时间复杂度（如 $\Omicron (m^2n)$）但更好想好写的做法的人，在此向大家介绍我们的算法。（注：上述时间复杂度均可被构造数据卡满）

衷心致谢各位巨佬：合作者 @CuteLord、组题人 @AKPC、Hacker @20111019Yu @qnqfff @chenxumin1017 @ycy1124、部分代码提供者 @Kaf_yoU、给我讲过课的学长 @querycol。（注：本文中他人思路与代码均已获得线下授权）

## P2. 题意简述

给定长度为 $n$ 的初始全为 $0$ 的颜色序列 $S$ 和目标序列 $T$ 和 $m$ 个形如 $(l_i,r_i,c_i)$ 的操作。

求出长度为 $m$ 的任一满足在 $S$ 按该排列依次执行操作后能使 $S=T$ 的序列 $p$，或返回无解。

## P3. 思维路径

### 做法 0：正序操作

本题显然正序考虑会有问题，因为正序覆盖后是没法快速确定终状态下每个位置是什么颜色的。

本部分期望复杂度 $\Omicron (m! \times n)$，期望得分 $5$，未实际测试。

本做法不可优化。

### 做法 1-0：倒序操作

考虑正难则反，我们倒序考虑操作序列 $p$。

倒序生成操作序列的好处在于后面的操作对前面的操作不会产生影响，可将构造转化为判断。

暴力的处理是显然的，每轮枚举 $m$ 个操作，对于每一轮的判断：

1. 令当前操作为 $(l,r,c)$，若当前操作还未执行，枚举区间内所有位置，若当前位置满足：

   1. 在前面的操作中已被染色。

   2. 未被染过且颜色为 $c$。

   两者其一，则当前位置合法。

2. 当区间内所有位置均合法时，该操作可被执行，将区间内所有点标记为已被染色。

本部分随机数据下最优复杂度 $\Omicron (mn\sqrt m)$，最坏复杂度 $\Omicron (m^2n)$，期望得分 $15$，实际得分 $27$。

:::info[实现 1-0（Creater: @Kaf_yoU）]

```cpp
vector <int> ans (m + 1);
bitset <N> tag, chs;
for (int i = m; i; i --)
{
    bool can_get = false;
    for (int j = 1; j <= m; j ++)
    {
        if (chs[j]) continue;
        bool flag = true;
        for (int l = s[j].l; l <= s[j].r; l ++)
            if (b[l] != s[j].c && !tag[l])
                flag = false, break;
        if (flag)
        {
            ans[i] = j, chs[j] = true;
            for (int l = s[j].l; l <= s[j].r; l ++)
                tag[l] = true;
            can_get = true;
            break;
        }
    }
    if (!can_get) return cout << "NE", 0;
}
cout << "DA\n";
for (int i = 1; i <= m; i ++) cout << ans[i] << ' ';
```

[评测记录（13.69s）](https://www.luogu.com.cn/record/242042453)
:::

本做法瓶颈在于内层循环的遍历，可以优化。

### 做法 1-1：倒序枚举 + 并查集优化遍历（Idea：@M_CI）

显然，被染过色的位置实际上是不用遍历到的，我们只需要判断区间内未被染色的点是否和 $c$ 为同颜色。

我们需要跳过这些无用的位置，也即找到每个位置后的下一个有用位置。

我在思考时联想到了 @querycol 暑假讲过的[一道题](https://www.luogu.com.cn/problem/P2391)。

这个题使用了并查集优化遍历的 trick，使得所有操作均摊 $\Omicron (n)$。

具体的，我们开一个大小为 $n$ 的并查集 $f$，$f_i$ 表示 $i \sim n$ 中第一个有用位置。

设当前在位置 $p$，则每次判断直接跳到 $find (p+1)$ 即可。

染色操作即在跳的同时合并 $p$ 和 $find (p+1)$。

本部分随机数据下最优复杂度 $\Omicron (m\sqrt{mn})$，最坏复杂度 $\Omicron (m^2n)$，期望得分 $15$，实际得分 $100$。

:::info[实现 1-1（Creater: @M_CI）]

```cpp
const int N=5e5+2;
int n,m,l[N],r[N],c[N],b[N],f[N],u[N],a[N];
vector<int> ans;

int find (int x) { return f[x]==x? x: f[x]=find (f[x]); }
bool check () { for (int i=1;i<=n;i++) if (b[i]!=a[i]) return 0; return 1; }

void Solve () {
  cin>> n>> m,f[n+1]=n+1,ans.clear (),ans.shrink_to_fit ();
  for (int i=1;i<=m;i++) cin>> l[i]>> r[i]>> c[i];
  for (int i=1;i<=n;i++) cin>> b[i],f[i]=i;
  for (int j=1;j<=m;j++) {
    bool fg=0;
    for (int i=1,p,fl;p=0,fl=1,i<=m;i++) {
      if (u[i]) continue;
      for (p=find (l[i]);p<=r[i];p=find (p+1)) if (c[i]!=b[p]) { fl=0; break; }
      if (fl) { fg=1; for (p=find (l[i]);p<=r[i];p=find (p+1)) f[p]=f[find (p+1)],a[p]=c[i]; ans.emplace_back (i),u[i]=j; }
    }
    if (ans.size ()==m||!fg) break;
  }
  if (ans.size ()<m) cout<< "NE\n";
  else assert (check ()),cout<< "DA\n",reverse (ans.begin (),ans.end ()),Print ("",ans.begin ()," ",ans.end (),"\n");
}
```

[评测记录（408ms）（前最优解）](https://www.luogu.com.cn/record/242017167)
:::

本做法瓶颈仍在于内层循环的遍历，可以优化。

### 做法 1-2：倒序枚举 + 线段树（Idea：@CuteLord）

思考一个问题：我们为什么要遍历？

遍历的作用仅在于**区间**判断与**区间**修改，而对于区间上的操作显然可以想到线段树。

我们对于每个线段树上节点维护一个状态 $x$，$x$ 有以下几种情况：

1. $x \ge 0$：节点维护的区间内未染色的位置均为颜色 $x$。

2. $x=-1$：节点维护的区间已被染色。

3. $x=-inf$：节点维护的区间不符合上述两种情况，即区间不合法。

这样就可以 $\Omicron (\log_2n)$ 判断区间合法性了。

不清楚的请看合并节点（即 `comb`）的实现：

```cpp
Node comb (Node x,Node y) { return {x.l,y.r,(x.k==y.k||!~x.k||!~y.k)? (~x.k? x.k: y.k): np}; }
```

本部分最优复杂度 $\Omicron (m\sqrt m\log_2n)$，最坏复杂度 $\Omicron (m^2\log_2n)$，期望得分 $27$，实际得分 $100$。

:::info[实现 1-2（Creater: @CuteLord）]

```cpp
const int N=5e5+10,inf=1145141919;
int n,m;
int b[N];
struct op{
    int l,r,c,id;
}e[N];
namespace Seg{
    #define ls id<<1
    #define rs id<<1|1
    int tr[N<<2];
    bool la[N<<2];
    void push_up(int id){tr[id]=((tr[ls]==tr[rs]||tr[ls]==-1||tr[rs]==-1)?(tr[ls]==-1?tr[rs]:tr[ls]):-inf);}
    void push_down(int id){
        if(la[id]){
            tr[ls]=tr[rs]=-1;
            la[ls]=la[rs]=1;
            la[id]=0;
        }
    }
    void build(int id,int l,int r){
        if(l==r)return tr[id]=b[l],void();
        int mid=l+r>>1;
        build(ls,l,mid);
        build(rs,mid+1,r);
        push_up(id);
    }
    void upd(int id,int l,int r,int s,int t){
        if(s<=l&&r<=t){
            tr[id]=-1;
            la[id]=1;
            return;
        }push_down(id);
        int mid=l+r>>1;
        if(s<=mid)upd(ls,l,mid,s,t);
        if(mid<t)upd(rs,mid+1,r,s,t);
        push_up(id);
    }
    int query(int id,int l,int r,int s,int t){
        if(s<=l&&r<=t)return tr[id];
        push_down(id);
        int mid=l+r>>1;
        if(t<=mid)return query(ls,l,mid,s,t);
        if(mid<s)return query(rs,mid+1,r,s,t);
        int a=query(ls,l,mid,s,t),b=query(rs,mid+1,r,s,t);
        return (a==b||a==-1||b==-1)?(a==-1?b:a):-inf;
    }
}using namespace Seg;
stack<int>ans;
bool vis[N];
bool cmp(op x,op y){
	int a1=x.r-x.l+1,b1=x.l,c1=x.r,d1=x.c,e1=x.id;
	int a2=y.r-y.l+1,b2=y.l,c2=y.r,d2=y.c,e2=y.id;
	return a1==a2?(b1==b2?(c1==c2?(d1==d2?e1<=e2:d1<d2):c1<c2):b1<b2):a1<a2; 
}
signed main(){
    n=read(),m=read();
    for(int i=1;i<=m;i++){
    	e[i]={read(),read(),read(),i};
	}
    for(int i=1;i<=n;i++)b[i]=read();
    build(1,1,n);
    sort(e+1,e+1+m,cmp);
    bool awa=0;
    for(int i=1;i<=m;i++){
        int last=ans.size();
        for(int j=1;j<=m;j++){
        	if(vis[j])continue;
            int tmp=query(1,1,n,e[j].l,e[j].r);
            if(tmp==e[j].c||tmp==-1){
            	vis[j]=1;
                ans.push(e[j].id);
                upd(1,1,n,e[j].l,e[j].r);
            }
        }if(last==ans.size())break;
    }
    if(ans.size()!=m)puts("NO");
    else{
        puts("YES");
        while(!ans.empty())write(ans.top(),-1),ans.pop();
    }
#if DEBUG
    debug();
#endif
    return 0;
}
```

[评测记录（3.37s）](https://www.luogu.com.cn/record/242004998)
:::

:::info[实现 1-2（Creater：@M_CI）]

```cpp
class Node { public: int l,r,k; } Ni={};
class Tag { public: bool f; bool operator != (const Tag &tg) const { return f!=tg.f; }} Ti={};
class SGT {
  public:
  #define ls (rt<<1)
  #define rs (rt<<1|1)
  #define mid (l+r>>1)
  Node tr[N<<2]; Tag tg[N<<2];
  Node comb (Node x,Node y) { return {x.l,y.r,(x.k==y.k||!~x.k||!~y.k)? (~x.k? x.k: y.k): np}; }
  void push_up (int rt) { tr[rt]=comb (tr[ls],tr[rs]); }
  Node NTag (Node x,Tag y) { return {x.l,x.r,y.f? -1: x.k}; }
  Tag TTag (Tag x,Tag y) { return {x.f|y.f}; }
  void change (int rt,Tag v) { tr[rt]=NTag (tr[rt],v),tg[rt]=TTag (tg[rt],v); }
  void push_down (int rt) { if (tg[rt]!=Ti) change (ls,tg[rt]),change (rs,tg[rt]),tg[rt]=Ti; }
  void build (int rt,int l,int r) {
    tr[rt]=Ni,tr[rt].l=l,tr[rt].r=r,tg[rt]=Ti;
    if (l==r) return tr[rt].k=b[l],void ();
    build (ls,l,mid),build (rs,mid+1,r),push_up (rt);
  }
  void modify (int rt,int lp,int rp) {
    int l=tr[rt].l,r=tr[rt].r;
    if (l>=lp&&r<=rp) return change (rt,{1});
    push_down (rt);
    if (lp<=mid) modify (ls,lp,rp);
    if (rp>mid) modify (rs,lp,rp);
    push_up (rt);
  }
  Node query (int rt,int lp,int rp) {
    int l=tr[rt].l,r=tr[rt].r;
    if (l>=lp&&r<=rp) return tr[rt];
    push_down (rt);
    if (rp<=mid) return query (ls,lp,rp);
    if (lp>mid) return query (rs,lp,rp);
    return comb (query (ls,lp,rp),query (rs,lp,rp));
  }
  bool check (int rt,int lp,int rp) {
    int l=tr[rt].l,r=tr[rt].r;
    if (l==r) return (!b[l]&&!tr[rt].k)||(b[l]&&!~tr[rt].k);
    push_down (rt);
    if (rp<=mid) return check (ls,lp,rp);
    if (lp>mid) return check (rs,lp,rp);
    return check (ls,lp,rp)&check (rs,lp,rp); 
  }
  #undef ls
  #undef rs
  #undef mid
} sgt;
void Solve () {
  sgt.build (1,1,n);
  for (int j=1,fg;fg=0,j<=m;j++) {
    for (int i=1,v;i<=m;i++) {
      if (u[i]) continue;
      v=sgt.query (1,g[i].l,g[i].r).k;
      if (v==g[i].c||!~v) fg=1,sgt.modify (1,g[i].l,g[i].r),ans.emplace_back (g[i].i),u[i]=j;
    }
    if (ans.size ()==m) break;
    if (!fg) break;
  }
  if (ans.size ()<m||!sgt.check (1,1,n)) cout<< "NO\n";
  else cout<< "YES\n",reverse (ans.begin (),ans.end ()),Print ("",ans.begin ()," ",ans.end (),"\n");
}
```

[评测记录（4.61s）](https://www.luogu.com.cn/record/242039476)
:::

本做法已达到 brute force 能达到的最优复杂度。

## P4. 解释 & 澄清

你可能会疑惑上述算法及其复杂度的正确性，我将对其进行解释。

### 解释 #0. 关于时间复杂度

上述做法的最优复杂度中均包含根号，下对各个根号进行解释：

1. 对于做法 1-0、做法 1-1、做法 1-2 复杂度中的 $\Omicron (\sqrt m)$，因为随机数据下每轮平均会处理 $\Omicron (\sqrt m)$ 个操作，所以外层循环平均运行次数为 $\Omicron (\frac{m}{\sqrt m})=\Omicron (\sqrt m)$。

2. 对于做法 1-1 复杂度中的 $\Omicron (\sqrt n)$，因为随机数据下区间长度平均为 $\Omicron (\sqrt n)$，所以内层循环平均运行次数为 $\Omicron (\sqrt n)$。

### 解释 #1. 关于正确性

为保证上述复杂度本身的正确性，我们进行如下两操作：

1. 当当前轮次结束时已经做完了 $m$ 个操作时，退出操作。

2. 当当前轮次无法进行任何操作时，无解。

从而保证上述做法不会在随机数据下退化到最坏复杂度。

### 解释 #2. 关于判无解

这部分针对做法 1-2。

我们发现该做法在执行的时候无法同时得出最终的 $S$，也就无法像做法 1-0 与做法 1-1 一样直接比较 $S$ 与 $T$ 判无解。

注意到实现中我们将标记推到叶子节点，并判断每个位置的染色情况。

这实际上就是特判区间内有 $0$ 的情况，在后面正解部分亦会提到。

## P5. 优化

我们一直在优化做法复杂度，但是对于某些构造数据，我们的做法仍会去世，这时就要对于所有能使复杂度爆炸的情况进行考虑。

注：此处不包括**操作完则退出**、**不可操作则退出**等基础优化，原因参见 P4。

### 优化 #0：正反遍历（Idea：@CuteLord）

有些数据可能使用如下类型的 Maker 构造：

:::info[Maker #0（Idea：@20111019Yu）（Creater：@M_CI）]

```cpp
#include <bits/stdc++.h>
using namespace std;

int main () {
	freopen ("data.in","w",stdout);
	cout<< "500000 500000\n";
	for (int i=1;i<=500000;i++) cout<< i<< " 500000 "<< 500001-i<< "\n";
	for (int i=1;i<=500000;i++) cout<< 500001-i<< " ";
	return 0;
}
```

:::

原理是把每轮可用的区间放到较后的位置，使得轮数变多卡满复杂度。

既然把可用的放到后面，那我们就正反各跑一遍就可以了。

:::info[优化 #0（Creater：@CuteLord）]

```cpp
int last=ans.size();
for(int j=1;j<=m;j++){
    // cerr<<j<<endl;
  if(vis[j])continue;
    int tmp=query(1,1,n,e[j].l,e[j].r);
    if(tmp==e[j].c||tmp==-1){
      vis[j]=1;
        ans.push(e[j].id);
        cf[e[j].l]++;
        cf[e[j].r+1]--;
        upd(1,1,n,e[j].l,e[j].r);
    }
}if(last==ans.size())break;
last=ans.size();
for(int j=m;j>=1;j--){
  if(vis[j])continue;
    int tmp=query(1,1,n,e[j].l,e[j].r);
    if(tmp==e[j].c||tmp==-1){
      vis[j]=1;
        ans.push(e[j].id);
        cf[e[j].l]++;
        cf[e[j].r+1]--;
        upd(1,1,n,e[j].l,e[j].r);
    }
}if(last==ans.size())break;
```

:::

:::info[优化 #0（Creater：@M_CI）]

```cpp
for (int i=1,p,fl;p=0,fl=1,i<=m;i++) {
  if (u[i]) continue;
  for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) if (g[i].c!=b[p]) { fl=0; break; }
  if (fl) { fg=1; for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) f[p]=f[find (p+1)],a[p]=g[i].c; ans.emplace_back (g[i].i),u[i]=j; }
}
if (ans.size ()==m) break;
for (int i=m,p,fl;p=0,fl=1,i>=1;i--) {
  if (u[i]) continue;
  for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) if (g[i].c!=b[p]) { fl=0; break; }
  if (fl) { fg=1; for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) f[p]=f[find (p+1)],a[p]=g[i].c; ans.emplace_back (g[i].i),u[i]=j; }
}
if (ans.size ()==m) break;
```

:::

### 优化 #1：排序（Idea：@M_CI）

要是可用区间都在给定的原操作序列中间就不好了。

我们大胆猜测：更长的区间一定更容易判断失败，因为其中需要判断的位置更多。

这是有一定道理的，所以我们显然可以排序使区间长度短的在前面，长的在后面。

:::info[优化 #1（Creater：@M_CI）]

```cpp
class P {
  public: int l,r,c,i;
  int len () { return r-l+1; }
  bool operator < (const P &p) const { return r-l+1!=p.r-p.l+1? r-l+1<p.r-p.l+1: (l!=p.l? l<p.l: (r!=p.r? r<p.r: (c!=p.c? c<p.c: i<p.i))); }
} g[N];

sort (g+1,g+m+1);
```

:::

### 优化 #2：对操作区间总长进行分治（Idea：@M_CI）

事先声明：我研究该优化时并未套取任何数据。

我们发现，做法 1-1 非常依赖于操作区间总长。

当区间总长小于一个阈值时，我们使用常数较小的做法 1-1，否则使用较为稳定的做法 1-2。

这三个优化已经可以反制很多普通的构造数据了。

## P6. Hack & Anti-Hack

但，没有波折的故事，怎么会有趣呢。

为了造就戏剧性，我在校内 OJ 通过此题后邀请到了 @AKPC @20111019Yu @qnqfff @chenxumin1017 等一众巨佬来 Hack 我的代码。

也算是为了做好 Tester 的本职，正式联考的时候总不能放这种东西过了。

### Hack #0：对于做法 1-1 的 Hack（Idea：@qnqfff）

非常好 Hack，不过我没有理解其原理：

:::info[Hack #0（Creater：@qnqfff）]

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
signed main(){
	freopen("1.in","w",stdout);
	int n=5e5,m=n/2+1;
	cout<<n<<' '<<m<<'\n';
	cout<<1<<' '<<n<<' '<<1<<'\n';
	deque<array<int,3>>V;
	for(int i=n/2,op=0;i;i--,op^=1){
		if(!op) V.push_back({n/2+i,n,i+1});
		else V.push_front({n/2+i,n,i+1});
	}
	for(;!V.empty();V.pop_front()) cout<<V.front()[0]<<' '<<V.front()[1]<<' '<<V.front()[2]<<'\n';
	for(int i=1;i<=n/2;i++) cout<<1<<' ';
	for(int i=1;i<=n/2;i++) cout<<i+1<<' ';
	return 0;
}
```

:::

该数据并未 Hack 成功。

### Hack #1：对于做法 1-1 与 1-2 的 Hack（Idea：@20111019Yu）

非常简单，就是随机数据，但是把有用的块全堆到了中间。

使用优化 #1 可以通过。

该数据 Hack 掉了我和 @CuteLord 的实现，现已通过。

### Hack #2：对于做法 1-1 的 Hack（Idea：@chenxumin1017）

也非常简单，卡满区间总长。

:::info[Hack #2（Creater：@chenxumin1017）]

```cpp
#include <bits/stdc++.h>
using namespace std;

int main () {
    freopen ("data.in","w",stdout);
    cout<< "500000 500000\n";
    for (int i=1;i<=500000;i++) cout<< "1 500000 1\n";
    for (int i=1;i<500000;i++) cout<< "1 ";
    cout << "2\n"
    return 0;
}
```

:::

使用优化 #2 可以通过。

该数据 Hack 掉了我的实现，现已通过。

### Hack #3 #5：对于判无解部分的 Hack（Idea：@20111019Yu @ycy1124）

**这一点很重要，即使您写的是正解也可以阅读本部分。**

下面给出一组数据：

```
3 1
1 3 1
1 0 1
```

显然无解，但您的做法可能判为有解。

为什么？因为您的实现忽略了操作完的 $S$ 和 $T$ 仍不相等的情况。

做法 1-1 解决这个问题的办法是染色的同时记录每个被染色的点最终的颜色状态。

做法 1-2 解决这个问题的办法是写一个 $push$ 把所有标记都推到线段树叶子节点判断最终状态是否和 $T$ 一样。

该数据 Hack 掉了我和 @CuteLord 的实现，现已通过。

### Hack #4：对于做法 1-1 与 1-2 的 Hack（Idea：@qnqfff）

这是最强劲的一组 Hack。

:::info[Hack #4（Creater：@qnqfff）]

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
signed main(){
	freopen("1.in","w",stdout);
	int n=5e5,m=n/2;
	cout<<n<<' '<<m<<'\n';
	cout<<1<<' '<<n<<' '<<1<<'\n';
	deque<array<int,3>>V;
	for(int i=n/2-1,op=0;i;i--,op^=1){
		if(!op) V.push_back({n/2+i,n,i+1});
		else V.push_front({n/2+i,n/2+i+1,i+1});
	}
	for(;!V.empty();V.pop_front()) cout<<V.front()[0]<<' '<<V.front()[1]<<' '<<V.front()[2]<<'\n';
	for(int i=1;i<=n/2;i++) cout<<1<<' ';
	for(int i=1;i<=n/2;i++) cout<<i+(i!=n/2)<<' ';
	return 0;
}
```

:::

该数据能使上述假算跑满，其原理为使可行解中相邻操作编号差的绝对值极大，也即每轮能做出的操作极少。

如果面向数据编写新一版代码，那就背离了暴力过题的本心——利用最本质的思考和最简单的代码拿到最多的分数。

我们的计划，到这里就终止了。

该数据 Hack 掉了我和 @CuteLord 的实现。

## P7. 完整代码

暴力拿最优解当然是喜闻乐见的，至少曾经拿过。

下面给出码量 12k 码长 300 行的完整代码，谨慎阅读。

:::info[完整实现（Creater：@M_CI）]

```cpp
/*
 * @Author: M_CI
 * @Date: 25/10/21 16:04:42
 * @LastEditors: M_CI
 * @LastEditTime: 25/10/22 16:54:02
 * @Description: M_CI's Rubbish Lab
 * Copyright (c) 2025 by M_CI, All Rights Reserved. 
 * LG: 556851 CF: M_CI AT: MCI1894 Github: M-CI-TY
 * Email: mci1894lh@outlook.com QQ: 3628261474
 */
#include <bits/stdc++.h>
#include <bits/extc++.h>
using namespace std;

// #pragma GCC optimize(3,"Ofast","inline")
#define LL long long
#define L128 __int128
#define pii pair<int,int>
#define fi first
#define se second

class IOS { public: IOS () { cin.tie (0)->sync_with_stdio (0); }} IOS;
namespace FastIO {
  const int SZ=1<<20,LN=64;
  char buf[SZ],*ps(buf),*pt(buf),pbuf[SZ],*pp(pbuf);
  char getchar () { return ps==pt&&(pt=buf+fread (ps=buf,1,SZ,stdin))==buf? EOF: *ps++; }
  void putchar (char c) { pp-pbuf==SZ&&fwrite (pp=pbuf,1,SZ,stdout),*pp++=c; }
  class Reader {
    public:
    Reader& operator >> (char &c) { for (c=getchar ();!isgraph (c);c=getchar ()); return *this; }
    Reader& operator >> (char *s) { char c; for (*this>> c;isgraph (c);c=getchar ()) *s++=c; *s='\0'; return *this; }
    Reader& operator >> (string &s) { s=""; char c; for (*this>> c;isgraph (c);c=getchar ()) s+=c; return *this; }
    template<typename T> typename enable_if<is_integral<T>::value||is_same<T,L128>::value||is_same<T,unsigned L128>::value,Reader&>::type operator >> (T &x) {
      x=0; bool f=0; char c; for (*this>> c;!isdigit (c);c=getchar ()) f^=c=='-';
      for (;isdigit (c);c=getchar ()) x=x*10+(c&15); if (f) x=-x; return *this;
    }
    template<typename T> typename enable_if<is_floating_point<T>::value,Reader&>::type operator >> (T &x) {
      x=0; bool f=0; char c; for (*this>> c;!isdigit (c);c=getchar ()) f^=c=='-';
      for (;isdigit (c);c=getchar ()) x=x*10+(c&15); if (c=='.') { double g=0.1; for (*this>> c;isdigit (c);c=getchar ()) x=x+(c&15)*g,g*=0.1; } if (f) x=-x; return *this;
    }
    template<typename T> T read () { T x; return *this>> x,x; }
    Reader () {}
  } cin;
  class Writer {
    public:
    short prec=6;
    Writer& operator << (char c) { putchar (c); return *this; }
    Writer& operator << (char *s) { while (*s) putchar (*s++); return *this; }
    Writer& operator << (const char *s) { while (*s) putchar (*s++); return *this; }
    Writer& operator << (string s) { for (char c: s) putchar (c); return *this; }
    template<typename T> typename enable_if<is_integral<T>::value||is_same<T,L128>::value||is_same<T,unsigned L128>::value,Writer&>::type operator << (T x) {
      if (x<0) putchar ('-'),x=-x; short tp=0,s[LN]; do { s[++tp]=x%10,x/=10; } while (x);
      while (tp) putchar (s[tp--]^48); return *this;
    }
    template<typename T> typename enable_if<is_floating_point<T>::value,Writer&>::type operator << (T x) {
      x+=5*pow (10,-prec-1); if (x<0) putchar ('-'),x=-x; if (isinf (x)) return *this<< "inf"; if (isnan (x)) return *this<< "nan";
      LL y=static_cast<LL> (x); x-=y,*this<< y; if (prec>0) { putchar ('.'); for (int i=0;i<prec;i++) x*=10,y=static_cast<LL> (x),putchar (y%10^48),x-=y; } return *this;
    }
    void set_precision (short _prec) { prec=_prec; }
    Writer () {} ~Writer () { fwrite (pbuf,1,pp-pbuf,stdout); }
  } cout;
  #define cin FastIO::cin
  #define cout FastIO::cout
}
template<typename T> void Debug (const char *st,T l,const char *sc,T r,const char *ed) { cerr<< st; if (l<r) for (cerr<< (*l);++l<r;cerr<< sc<< (*l)); cerr<< ed; }
template<typename T> void Print (const char *st,T l,const char *sc,T r,const char *ed) { cout<< st; if (l<r) for (cout<< (*l);++l<r;cout<< sc<< (*l)); cout<< ed; }

namespace Lab {
  const int N=5e5+2,np=-2;
  LL LIMM=1e10,LIMS=1e10,LIMK=4e10,LIMA=2.5e11,LIMX=1e4;
  int n,m,b[N],u[N];
  vector<int> ans;
  class P {
    public: int l,r,c,i;
    int len () { return r-l+1; }
    bool operator < (const P &p) const { return r-l+1!=p.r-p.l+1? r-l+1<p.r-p.l+1: (l!=p.l? l<p.l: (r!=p.r? r<p.r: (c!=p.c? c<p.c: i<p.i))); }
  } g[N];

  LL sl; LL sLen () { LL rs=0; for (int i=1;i<=m;i++) rs+=g[i].len (); return rs; }
  int ml; int mLen () { int rs=0; for (int i=2;i<=m;i++) rs=max (rs,abs (g[i].len ()-g[i-1].len ())); return rs; }
  int rcl; int calc (LL sl,int ml) { return sl<=LIMA? (ml<=LIMX? (sl<=LIMK? 0: 2): (sl<=LIMM? 0: (sl<=LIMS? 1: 2))): 3; }
  void print () { ans.size ()<m? cout<< "NO\n",void (): (cout<< "YES\n",reverse (ans.begin (),ans.end ()),Print ("",ans.begin ()," ",ans.end (),"\n")); }
  
  namespace Gokai_DSU {
    int f[N],a[N];
    bool Check () { return rcl==0; }
    int find (int x) { return f[x]==x? x: f[x]=find (f[x]); }
    bool check () { for (int i=1;i<=n;i++) if (b[i]!=a[i]) return 0; return 1; }
    void Solve () {
      iota (f+1,f+n+2,1);
      for (int j=1,fg;fg=0,j<=-~(m>>1);j++) {
        for (int i=1,p,fl;p=0,fl=1,i<=m;i++) {
          if (u[i]) continue;
          for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) if (g[i].c!=b[p]) { fl=0; break; }
          if (fl) { fg=1; for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) f[p]=f[find (p+1)],a[p]=g[i].c; ans.emplace_back (g[i].i),u[i]=j; }
        }
        if (ans.size ()==m) break;
        for (int i=m,p,fl;p=0,fl=1,i>=1;i--) {
          if (u[i]) continue;
          for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) if (g[i].c!=b[p]) { fl=0; break; }
          if (fl) { fg=1; for (p=find (g[i].l);p<=g[i].r;p=find (p+1)) f[p]=f[find (p+1)],a[p]=g[i].c; ans.emplace_back (g[i].i),u[i]=j; }
        }
        if (ans.size ()==m) break;
        if (!fg) break;
      }
      !check ()? cout<< "NO\n",void (): print ();
    }
  }

  namespace Gokai_SGT {
    bool Check () { return rcl==1; }
    class Node { public: int l,r,k; } Ni={};
    class Tag { public: bool f; bool operator != (const Tag &tg) const { return f!=tg.f; }} Ti={};
    class SGTG {
      public:
      #define ls (rt<<1)
      #define rs (rt<<1|1)
      #define mid (l+r>>1)
      Node tr[N<<2]; Tag tg[N<<2];
      Node comb (Node x,Node y) { return {x.l,y.r,(x.k==y.k||!~x.k||!~y.k)? (~x.k? x.k: y.k): np}; }
      void push_up (int rt) { tr[rt]=comb (tr[ls],tr[rs]); }
      Node NTag (Node x,Tag y) { return {x.l,x.r,y.f? -1: x.k}; }
      Tag TTag (Tag x,Tag y) { return {x.f|y.f}; }
      void change (int rt,Tag v) { tr[rt]=NTag (tr[rt],v),tg[rt]=TTag (tg[rt],v); }
      void push_down (int rt) { if (tg[rt]!=Ti) change (ls,tg[rt]),change (rs,tg[rt]),tg[rt]=Ti; }
      void build (int rt,int l,int r) {
        tr[rt]=Ni,tr[rt].l=l,tr[rt].r=r,tg[rt]=Ti;
        if (l==r) return tr[rt].k=b[l],void ();
        build (ls,l,mid),build (rs,mid+1,r),push_up (rt);
      }
      void modify (int rt,int lp,int rp) {
        int l=tr[rt].l,r=tr[rt].r;
        if (l>=lp&&r<=rp) return change (rt,{1});
        push_down (rt);
        if (lp<=mid) modify (ls,lp,rp);
        if (rp>mid) modify (rs,lp,rp);
        push_up (rt);
      }
      Node query (int rt,int lp,int rp) {
        int l=tr[rt].l,r=tr[rt].r;
        if (l>=lp&&r<=rp) return tr[rt];
        push_down (rt);
        if (rp<=mid) return query (ls,lp,rp);
        if (lp>mid) return query (rs,lp,rp);
        return comb (query (ls,lp,rp),query (rs,lp,rp));
      }
      bool check (int rt,int lp,int rp) {
        int l=tr[rt].l,r=tr[rt].r;
        if (l==r) return (!b[l]&&!tr[rt].k)||(b[l]&&!~tr[rt].k);
        push_down (rt);
        if (rp<=mid) return check (ls,lp,rp);
        if (lp>mid) return check (rs,lp,rp);
        return check (ls,lp,rp)&check (rs,lp,rp); 
      }
      #undef ls
      #undef rs
      #undef mid
    } sgtg;
    void Solve () {
      sgtg.build (1,1,n);
      for (int j=1,fg;fg=0,j<=-~(m>>1);j++) {
        for (int i=1,v;i<=m;i++) {
          if (u[i]) continue;
          v=sgtg.query (1,g[i].l,g[i].r).k;
          if (v==g[i].c||!~v) fg=1,sgtg.modify (1,g[i].l,g[i].r),ans.emplace_back (g[i].i),u[i]=j;
        }
        if (ans.size ()==m) break;
        for (int i=m,v;i>=1;i--) {
          if (u[i]) continue;
          v=sgtg.query (1,g[i].l,g[i].r).k;
          if (v==g[i].c||!~v) fg=1,sgtg.modify (1,g[i].l,g[i].r),ans.emplace_back (g[i].i),u[i]=j;
        }
        if (ans.size ()==m) break;
        if (!fg) break;
      }
      !sgtg.check (1,1,n)? cout<< "NO\n",void (): print ();
    }
  }

  namespace Gokai {
    bool Check () { return rcl<=1; }
    void Solve () {
      if (Gokai_DSU::Check ()) return Gokai_DSU::Solve ();
      if (Gokai_SGT::Check ()) return Gokai_SGT::Solve ();
    }
  }

  namespace Seikai_Sadistic {
    int pr[N],tg[N];
    queue<int> tmp;
    bool Check () { return rcl==2; }
    class Node { public: int k,f; vector<int> g; };
    class SGTS {
      public:
      #define ls (rt<<1)
      #define rs (rt<<1|1)
      #define mid (l+r>>1)
      Node tr[N<<2];
      void ins (int rt,int l,int r,int k) {
        if (g[k].l<=l&&g[k].r>=r) return tg[k]++,tr[rt].g.emplace_back (k);
        if (g[k].l<=mid) ins (ls,l,mid,k); if (g[k].r>mid) ins (rs,mid+1,r,k);
      }
      void push (int rt,int c,bool fl) { for (int i: tr[rt].g) if ((g[i].c==c)==fl) if (!--tg[i]) tmp.push (i); }
      void push_up (int rt) {
        int lck=tr[rt].k;
        tr[rt].k=(tr[ls].k==tr[rs].k? tr[ls].k: (!tr[ls].k||!tr[rs].k? tr[ls].k|tr[rs].k: -1));
        if (!tr[rt].f&&~tr[rt].k) tr[rt].f=1,push (rt,tr[rt].k,1);
        if (tr[rt].f<=1&&!tr[rt].k) tr[rt].f=2,push (rt,lck,0);
      }
      void build (int rt,int l,int r) {
        if (l==r) return tr[rt].k=b[l],tr[rt].f=1,push (rt,tr[rt].k,1);
        build (ls,l,mid),build (rs,mid+1,r),push_up (rt);
      }
      void del (int rt,int l,int r,int k) {
        if (g[k].l<=l&&g[k].r>=r&&!tr[rt].k) return ;
        if (l==r) return tr[rt].f=2,push (rt,tr[rt].k,0),tr[rt].k=0,void ();
        if (g[k].l<=mid) del (ls,l,mid,k); if (g[k].r>mid) del (rs,mid+1,r,k); push_up (rt);
      }
      bool check (int rt,int l,int r) { return (l==r? !tr[rt].k: check (ls,l,mid)&check (rs,mid+1,r)); }
      #undef ls
      #undef rs
      #undef mid
    } sgts;
    void Solve () {
      for (int i=1;i<=n;i++) pr[i]=pr[i-1]+!b[i];
      for (int i=1;i<=m;i++) if (pr[g[i].r]-pr[g[i].l-1]) return cout<< "NO\n",void ();
      for (int i=1;i<=m;i++) sgts.ins (1,1,n,i); sgts.build (1,1,n);
      for (int x;tmp.size ();ans.emplace_back (g[x].i),tmp.pop ()) x=tmp.front (),sgts.del (1,1,n,x);
      !sgts.check (1,1,n)? cout<< "NO\n",void (): print ();
    }
  }

  namespace Seikai_Masochistic {
    bool Check () { return rcl==3; }
    void Solve () { cerr<< "No Seikai DA☆ZE!!!",assert (0); }
  }

  namespace Seikai {
    bool Check () { return rcl>1; }
    void Solve () {
      if (Seikai_Sadistic::Check ()) return Seikai_Sadistic::Solve ();
      if (Seikai_Masochistic::Check ()) return Seikai_Masochistic::Solve ();
    }
  }

  void Solve () {
    cin>> n>> m,ans.clear (),ans.shrink_to_fit ();
    for (int i=1;i<=m;i++) cin>> g[i].l>> g[i].r>> g[i].c,g[i].i=i,u[i]=0;
    for (int i=1;i<=n;i++) cin>> b[i];
    sort (g+1,g+m+1),sl=sLen (),ml=mLen (),rcl=calc (sl,ml);
    if (Gokai::Check ()) return Gokai::Solve ();
    if (Seikai::Check ()) return Seikai::Solve ();
  }

  int Main (int T=1) { for (;T;T--) Solve (); return 0; }
}

signed main () {
  // freopen ("apollyon.in","r",stdin);
  // freopen ("apollyon.out","w",stdout);
  return Lab::Main ();
}

// 我常常追忆过去。

// 生命瞬间定格在脑海。
// 我将背后的时间裁剪、折叠、蜷曲，揉捻成天上朵朵白云。

// 云朵之间亦有分别：积云厚重，而卷云飘渺。
// 生命里震撼的场景掠过我的思绪便一生无法忘怀，而更为普通平常的记忆在时间的冲刷下只留下些许残骸。
// 追忆宛如入梦，太过清楚则无法愉悦自己的幻想，过分模糊却又坠入虚无。
// 只有薄雾间的山水，面纱下的女子，那恰到好处的朦胧，才能满足我对美的苛求。

// 追忆总在不经意间将我裹进泛黄的纸页里。
// 分别又重聚的朋友，推倒又重建的街道，种种线索协助着我从一个具体的时刻出发沿时间的河逆流而上。
// 曾经的日子无法重来，我只不过是一个过客。
// 但我仍然渴望在每一次追忆之旅中留下闲暇时间，在一个场景前驻足，在岁月的朦胧里瞭望过去的自己，感受尽可能多的甜蜜。
// 美好的时光曾流过我的身体，我便心满意足。

// 过去已经凝固，我带着回忆向前，只是时常疏于保管，回忆也在改变着各自的形态。
// 这给我的追忆旅程带来些许挑战。

// 我该在哪里停留？我问我自己。

```

[评测记录（653ms）（校内最优解）](https://www.luogu.com.cn/record/242254366)
:::

## P8. 正解

其实这并非本文重点，但需要提一嘴。

实际上，当你思考出做法 1 的时候，正解已经呼之欲出。

显然，操作区间的所有子区间如果都合法，那这个区间也一定合法。

我们使用线段树维护区间信息，还是一个 $x$，不过定义需要小改：

1. $x>0$，区间需要染颜色 $x$，可操作颜色 $x$。

2. $x=0$，区间已被标记，方案随意，可任意操作。

3. $x=-1$，区间要染 $\ge 2$ 种颜色，不可操作该区间。

需要判掉区间内有 $0$ 的情况，复杂度 $\Omicron (m\log_2n)$。

本部分请阅读 @_2eyks 的题解辅助理解。

:::info[实现（Creater：@M_CI）]

```cpp
int pr[N],tg[N];
queue<int> tmp;
class Node { public: int k,f; vector<int> g; };
class SGTS {
  public:
  #define ls (rt<<1)
  #define rs (rt<<1|1)
  #define mid (l+r>>1)
  Node tr[N<<2];
  void ins (int rt,int l,int r,int k) {
    if (g[k].l<=l&&g[k].r>=r) return tg[k]++,tr[rt].g.emplace_back (k);
    if (g[k].l<=mid) ins (ls,l,mid,k); if (g[k].r>mid) ins (rs,mid+1,r,k);
  }
  void push (int rt,int c,bool fl) { for (int i: tr[rt].g) if ((g[i].c==c)==fl) if (!--tg[i]) tmp.push (i); }
  void push_up (int rt) {
    int lck=tr[rt].k;
    tr[rt].k=(tr[ls].k==tr[rs].k? tr[ls].k: (!tr[ls].k||!tr[rs].k? tr[ls].k|tr[rs].k: -1));
    if (!tr[rt].f&&~tr[rt].k) tr[rt].f=1,push (rt,tr[rt].k,1);
    if (tr[rt].f<=1&&!tr[rt].k) tr[rt].f=2,push (rt,lck,0);
  }
  void build (int rt,int l,int r) {
    if (l==r) return tr[rt].k=b[l],tr[rt].f=1,push (rt,tr[rt].k,1);
    build (ls,l,mid),build (rs,mid+1,r),push_up (rt);
  }
  void del (int rt,int l,int r,int k) {
    if (g[k].l<=l&&g[k].r>=r&&!tr[rt].k) return ;
    if (l==r) return tr[rt].f=2,push (rt,tr[rt].k,0),tr[rt].k=0,void ();
    if (g[k].l<=mid) del (ls,l,mid,k); if (g[k].r>mid) del (rs,mid+1,r,k); push_up (rt);
  }
  bool check (int rt,int l,int r) { return (l==r? !tr[rt].k: check (ls,l,mid)&check (rs,mid+1,r)); }
  #undef ls
  #undef rs
  #undef mid
} sgts;
void Solve () {
  for (int i=1;i<=n;i++) pr[i]=pr[i-1]+!b[i];
  for (int i=1;i<=m;i++) if (pr[g[i].r]-pr[g[i].l-1]) return cout<< "NO\n",void ();
  for (int i=1;i<=m;i++) sgts.ins (1,1,n,i); sgts.build (1,1,n);
  for (int x;tmp.size ();ans.emplace_back (x),tmp.pop ()) x=tmp.front (),sgts.del (1,1,n,x);
  !sgts.check (1,1,n)? cout<< "NO\n",void (): print ();
}
```

[评测记录（4.13s）](https://www.luogu.com.cn/record/242255367)
:::

## P9. 后记 & 总结

> 大家如果真正想提升自己的水平的话，最好不要写乱搞暴力，去认真思考正解，这显然比水过一掉紫题要有用的多。

没有什么要说的了，总之祝大家 CSP / NOIP rp++ 罢。

最后以一张图总结这篇文章（From：某篇 JOI 题解）：

![](https://cdn.luogu.com.cn/upload/image_hosting/gj9394s6.png)

（翻译：乱搞做法）

## EX. 习题

学了方法就一定要能做题。

[P2391 白雪皑皑](https://www.luogu.com.cn/problem/P2391)

[P3987 我永远喜欢珂朵莉~](https://www.luogu.com.cn/problem/P3987)

[P5610 [Ynoi2013] 大学](https://www.luogu.com.cn/problem/P5610)

（注意到我并没有说过本部分都能暴力冲过）

**完结撒花！**
