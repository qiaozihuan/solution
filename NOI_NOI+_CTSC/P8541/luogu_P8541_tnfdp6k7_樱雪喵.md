根据 $64$ 次的限制，我们自信猜测做法是一个 $\log$ 带一些神秘常数。

先对 $\text{cute number}$ 打表，得到如下的序列：

$$
11011100111100011111000011111100000\dots
$$

发现每段连续的 $0$ 的个数是前面连续 $1$ 的个数减 $1$。

考虑我们根据已有信息比较容易求出什么，尝试找到最小的 $x$ 使 $a+x$ 与 $a$ 的答案不同。  

这个东西没有单调性，不能二分。但发现同为 $\log$ 数量级的还有倍增，而且这么搞貌似是对的。  
具体来说，根据这个数列的性质，因为 $0$ 和 $1$ 的连续段长度大致相等，不会出现在一步倍增中直接跳过了中间一个连续段的情况。  
那么我们枚举 $x=2^0,2^1,2^2,\dots,2^k$ 步，第一个与 $a$ 状态不同的位置一定恰好属于 $a$ 后面的那个连续段。

记这个位置为 $limit$，倍增到的最后一个合法位置为 $lst$。那么从 $lst$ 开始倒序倍增，每次尝试跳 $2^{k-1},2^{k-2},\dots,1$ 步，合法就跳，否则不动。最后所在的位置即为 $a$ 所在连续段的最后一位，记为 $l$。

同理，可以两次倍增求出 $l+1$ 所在连续段的最后一位 $r$。根据 $[l+1,r]$ 这段的长度和 $a$ 本身的状态，不难推算出答案。

这样做的询问次数是 $4 \log \sqrt n$ 的，无法通过。不过在倍增 $l+1$ 所在段时，我们先前已经知道了 $l$ 这一段的长度至少是 $2^k$，所以不用从 $1$ 开始枚举。  
加上这个优化，再仔细卡卡上下界，记忆化询问过的值就可以通过了。 

樱雪喵牌人形交互库不仅脑子不好眼神还不好，于是调了 $\inf$ 年。

```cpp
#define int long long
const int N=1e6+5;
int T;
int n=1e6,a[N],nw,mx;
map<int,int> vis;
il int f(int x)
{
    int f=upper_bound(a+1,a+n+1,x)-a;
    return x-a[f-1]<a[f]-x;
}
il int ask(int x)
{
    if(vis.count(x)) return vis[x];
    cout<<"? "<<x<<endl;
    int ans=read();
    return vis[x]=ans;
}
il int find(int x,int st)
{
    st=max(1ll,(st>>1));
    int now=ask(x);
    if(!x) nw=now;
    int qwq=0;
    for(int i=st;;i<<=1)
    {
        if(ask(x+i)!=now) break;
        else qwq=i;
    }
    mx=max(mx,qwq);
    for(int i=(qwq>>1);i;i>>=1) if(ask(x+qwq+i)==now) qwq+=i;
    return x+qwq;
}
signed main()
{
    for(int i=1;i<=n;i++) a[i]=i*i;
    T=read();
    while(T--)
    {
        mx=1;vis.clear();
        int l=find(0,1),r=find(l+1,mx);
        int len=r-l;
        if(nw==0)
        {
            int a=(len*2-2)/2;
            a=a*a-l-1;
            cout<<"! "<<a<<endl;
        }
        else
        {
            int a=(len*2)/2;
            a=a*a+len-l;
            cout<<"! "<<a<<endl;
        }
    }
    return 0;
}
/*
1101110011110001111100001111110000011111
*/
```
