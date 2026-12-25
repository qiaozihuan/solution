交互库自适应？这么坏！？


好吧，交互库自适应就是交互库一定会想办法让你询问尽可能多的次数，也就是对于询问一个区间 $[l,r]$ 他会返回比 $l$ 大或者比 $r$ 小所得区间最大的那个，那么不妨先做出到 $n$ 最优的贡献，设 $dp_i$ 表示确定一个数在区间 $[1,i]$ 中所需贡献的最小值即：

$$
dp_i=\min_{1\le l \le r \le i}\{\frac{1}{r-l+1}+dp_{\max\{r-1,n-l\}}\}
$$

然而这个是不漂亮的，因为我们已经通过~~一些办法~~知道此题需要决策性单调优化 DP，我们考虑将上面式子转化为一个可以来证明四边形不等式的一个形式，不妨设 $\max\{r-1,i-l\}\le j$ 则必有 $\begin{cases}r\le j+1\\l\ge i-j\end{cases}$ 所以呢，对于 $r-l+1\le 2j-i+2$，而我们可爱的交互库呢肯定是会取 $r-l+1$ 的最大值，即 $2j-i+2$ 所以转移式就变为：
$$
dp_i=\min_{\lceil\frac{i-2}{2} \rceil \le j < n}\{\frac{1}{2j-i+2}+dp_j\}
$$

不妨设 $w(j,i)=dp_j+\frac{1}{2j-i+2}$ 那么显然对于任意的 $a\le b \le c \le d$ 满足 $w(a,c)+w(b,d)\le w(a,d)+w(b,c)$ 的，所以满足决策性单调，顺带记录一下最优询问最后询问出来就可以了。

考虑二分队列，因为你必须求出所有 $dp_j$ 才能转移 $dp_i$ 有点烦。

:::success[[Ac Code](https://www.luogu.com.cn/record/290335481)]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define int long long
#define _ read<int>()
#define rint register int
inline bool blank(const char &x)
{
    return !(x^13)||!(x^9)||!(x^32)||!(x^10);
}
template<class T>inline T read()
{
    T r=0,f=1;char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(rint x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();(x^-1)&&blank(x);x=gc());
}
const int N=1e5+5;
double dp[N];
int opt[N],l[N],r[N];
inline double w(rint j,rint i)
{
    return dp[j]+1.0/(2.0*j-i+2.0);
} 
inline void solve(rint n)
{
    deque<int>q;dp[1]=0;q.push_front(1);l[1]=2,r[1]=min(n,3ll);
    for(rint j=2;j<=n;++j)
    {
        while(!q.empty()&&r[q.front()]<j) q.pop_front();
        dp[j]=w(q.front(),j);opt[j]=q.front();
        if(!q.empty()) l[q.front()]=j+1;
        while(!q.empty()&&w(j,l[q.back()])<w(q.back(),l[q.back()])) q.pop_back();
        if(q.empty()) l[j]=j+1,r[j]=min(n,2*j+1),q.push_back(j);
        else if(w(j,r[q.back()])>=w(q.back(),r[q.back()])) l[j]=r[q.back()]+1,r[j]=min(n,2*q.back()+1),q.push_back(j);
        else
        {
            rint L=l[q.back()],R=r[q.back()],mid,ans;
            while(L<=R)
            {
                mid=L+R>>1;
                if(w(j,mid)<w(q.back(),mid))
                {
                    ans=mid,R=mid-1;
                }
                else L=mid+1;
            }
            r[q.back()]=ans-1;l[j]=ans;r[j]=min(n,2*q.back()+1);q.push_back(j);
        }
        
    }
}
inline pair<int,int> qry(rint l,rint r)
{
    cout<<'?'<<' '<<l<<' '<<r<<endl;
    rint x=_,y=_;
    return {x,y};
}
inline int find(rint l,rint r)
{
    if(l==r) return l;
    rint R=l+opt[r-l+1],L=r-opt[r-l+1];
    auto p=qry(L,R);
    if(!p.second) return find(p.first+1,r);
    else if(p.second==1) return p.first;
    else return find(l,p.first-1);
}
signed main()
{
    rint n=_;
    solve(n);
    rint ans=find(1,n);
    pc('!'),pc(' ');out(ans);fflush(stdout);
    return 0;
}
```
:::
