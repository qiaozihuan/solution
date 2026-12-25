考虑全局询问怎么做。对于每一种颜色，记其第 $i$ 次出现位置为 $p_i$，特别的，在 $0$ 和 $n+1$ 上认为每一种颜色都出现了。 令 $f(i)=\dfrac{i(i+1)}{2}$，那么答案可以表示为 $f(n)-\sum_{i=1}f(p_i-p_{i-1})$ 因为 $f(i)$ 是上凸的，所以由调整法可以得知当 $p_i$ 放在一起（形成一个同色连续段）时，该颜色的贡献最小。

数学直觉告诉我们：将所有颜色按出现次数从小到大，轮流放在数组的左右两侧，此时得到的序列答案最小。考虑证明该结论，不妨令排序后的第 $i$ 种颜色出现了 $t_i$ 次。

考虑对于两个颜色 $i$ 和 $j$ 满足 $i<j$，且两个颜色左侧有 $L$ 个位置已经被占。如果 $j$ 放在 $i$ 右侧、左侧时，那么 $i,j$ 的贡献和分别为

$$
\begin{aligned}
2f(n)-(f(L)+f(n-L-t_i)+f(L+t_i)+f(n-L-t_i-t_j))\\
2f(n)-(f(L)+f(n-L-t_j)+f(L+t_j)+f(n-L-t_i-t_j))
\end{aligned}
$$

上式减下式，得到：

$$
\begin{aligned}
&f(n-L-t_j)+f(L+t_j)-f(n-L-t_i)-f(L+t_i)\\
=&(f(n-L-t_j)-f(n-L-t_i))+(f(L+t_j)-f(L+t_i))\\
=&(t_j-t_i)(t_j+t_i-n)\le 0
\end{aligned}
$$

因此让 $i$ 放 $j$ 左侧不会更劣。因为 $f(i)$ 是上凸的，所以 $i$ 会选择左右两侧中 $L$ 较小的一边放。因为 $t_i$ 递增，所以轮流放总是可以选到较小的一边。

考虑怎么做区间询问。注意到 $q$ 和 $n$ 的上界存在较大差异，且时限对树形数据结构较为宽松，不妨考虑莫队。令块长为 $\dfrac{n}{\sqrt q}$，可以做到 $O(n\sqrt q)$ 次移动和 $O(q)$ 次询问答案。一个广为人知的结论是任意正整数 $n$ 最多可以表示为 $O(\sqrt n)$ 个不同正整数的和，于是注意到只有 $O(\sqrt n)$ 个不同的出现次数。

考虑对于一类出现次数怎么快速算。记 $l_i$ 表示 $i$ 颜色放置时的 $L$，$t$ 为当前讨论的出现次数，$x$ 表示有 $x$ 中颜色出现次数为 $t$。那么由上述过程可以得出 $l_i=l_{i-2}+t_{i-2}$，启发我们对编号的奇偶性分类讨论。令当前出现次数编号最小的颜色为 $i$，做补集转化，求它不能做出贡献的区间数量，那么这个值为 $f(l_i)+f(n-l_i-t)$。$i+2$ 的值是 $f(l_i+t)+f(n-l_i-2t)$。考虑递推这个值，不妨先研究以下式子的值：

$$
\begin{aligned}
&f(a+x)+f(b-x)-f(a)-f(b)\\
=&\dfrac{(a+x+1)(a+x)}{2}-\dfrac{a(a+1)}{2}+\dfrac{(b-x)(b-x+1)}{2}-\dfrac{b(b+1)}{2}\\
=&\dfrac{1}{2}(x^2+2ax+x+x^2-2bx+x)\\
=&x^2+(a-b)x
\end{aligned}
$$

那么将真实数值带入得到：

$$
\begin{aligned}
&f(l_i+kt)+f(n-l_i-(k+1)t)-f(l_i)-f(n-l_i-t)\\
=&k^2t^2+k(2t+l_i-n)t
\end{aligned}
$$

那么只需要求 $\sum k$ 和 $\sum k^2$ 即可，这两个式子都有 $O(1)$ 求前缀和的方法。

于是时间复杂度就是 $O(q\sqrt n)$。

当然，要做到这个复杂度，需要注意找那 $O(\sqrt n)$ 个出现次数时，需要用一些 $O(1)$ 的维护方法，比如基数排序。

参考代码是 $O(q\sqrt n\log n)$ 的，块长经过微调。

```cpp
const int N=3e5+100,M=5e4+50,sz=1450;
int n,m,a[N],t[N],cnt[N],ct,bel[N],d[N];
ll Ans[M],nw;
struct Node{int l,r,id;}q[M];
bool cmp(Node x,Node y){
    return bel[x.l]!=bel[y.l] ? x.l<y.l : (bel[x.l]&1 ? x.r>y.r : x.r<y.r);
}
inline ll f(ll x){return x*(x+1)>>1;}
set<int> s;
void add(int x){
    int c=a[x];
    if(!t[c]) ++ct;
    --cnt[t[c]];
    if(t[c] && !cnt[t[c]]) s.erase(t[c]);
    ++t[c];
    if(t[c] && !cnt[t[c]]) s.insert(t[c]);
    ++cnt[t[c]];
}
void del(int x){
    int c=a[x];
    if(t[c]==1) --ct;
    --cnt[t[c]];
    if(t[c] && !cnt[t[c]]) s.erase(t[c]);
    --t[c];
    if(t[c] && !cnt[t[c]]) s.insert(t[c]);
    ++cnt[t[c]];
}
int b[600];
ll f0(ll x){return x*(x+1)*(2*x+1)/6;}
ll solve(int len){
    auto it=s.begin();
    int tot=0;
    while(it!=s.end()) b[++tot]=(*it),++it;
    int l[2],cur=0,lst;
    l[0]=l[1]=0;
    ll ans=0,nw;
    For(i,1,tot){
        int x=cnt[b[i]],t=b[i],L;
        if(x==1){
            ans+=f(l[cur])+f(len-l[cur]-t);
            l[cur]+=t;
            cur^=1;
            continue;
        }
        nw=f(l[cur])+f(len-l[cur]-t);
        L=(x+1)/2-1;
        ans+=(L+1)*nw+t*f(L)*(2*l[cur]-len+t)+f0(L)*t*t;
        l[cur]+=t*(L+1);

        lst=cur^1;
        nw=f(l[lst])+f(len-l[lst]-t);
        L=x/2-1;
        ans+=(L+1)*nw+t*f(L)*(2*l[lst]-len+t)+f0(L)*t*t;
        l[lst]+=t*(L+1);

        cur^=(x&1);
    }
    // cerr<<l[0]<<' '<<l[1]<<' '<<tot<<'\n';
    assert(l[0]+l[1]==len);
    return f(len)*ct-ans;
}
int main()
{
    // freopen("query.in","r",stdin);
    // freopen("query.out","w",stdout);
    n=read(),m=read();
    For(i,1,n) a[i]=read(),bel[i]=i/sz;
    For(i,1,m) q[i].l=read(),q[i].r=read(),q[i].id=i;
    sort(q+1,q+m+1,cmp);
    int l=1,r=0;
    For(i,1,m){
        while(q[i].l<l) add(--l);
        while(r<q[i].r) add(++r);
        while(l<q[i].l) del(l++);
        while(q[i].r<r) del(r--);
        Ans[q[i].id]=solve(r-l+1);
    }
    For(i,1,m) printf("%lld\n",Ans[i]);
    return 0;
}
```
