## 前言
感觉思路这种东西，你交互写过一点应该经验上的，可以秒掉。

但是调调不知道为什么猫猫调了特别久，唉。
## 思路分析
首先看 ez version，$12$ 的这个东西，先去数感一下。

交互题有一个挺不错的入手点就是拼凑交互次数，你将题目给你的那个常数，用 $\log n,\sqrt n,n.n^2$ 这类的状物尝试表示出来，对于思路会有一定的启发性。

同这题，我们考虑到如果能二分，那么二分需要的次数是 $9$ 次，剩下 $3$ 次可以考虑把他调整到能二分的状态。

注意到损坏的灯泡不会连续取反两次。

所以我们考虑先全部取反一下，再问一下。

如果数量不为 $n$ 就说明损坏的没取反，直接二分就好了。

如果为 $n$，那么我们可以再次全部取反。

此时损坏的灯泡不会取反，还是可以二分。

最大次数就是 $3+9=12$ 可以通过。

然后我们来考虑 hd version。

同样的思路，我们考虑往上面套套看。

第一次全部取反之后可能有三种结果：
1. 没有一个取反。
2. 取反了恰好一个。
3. 都取反了。

对于 $1$ 我们跑两次二分就可以了，总次数 $2+9+9=20$。

对于 $3$ 我们考虑再取反一次，然后又同 $1$ 了，总次数 $3+9+9=21$。

比较难以考虑的是 $2$ 怎么去做。

现在恰好有一个灯是灭的，那我们可以先把这个灯的位置二分出来。

那就是 $2+9=11$ 步。

接下来考虑另一盏灯。

你先给全部取反，那没找到的那个必然是暗了。

但这里有个问题啊，你不知道你找到的这个他是亮还是暗的。

所以你必须多花一步去确定没找到的那个在左边还是右边。

然后总步数就变成 $2+9+2+9=22$，喜提 $95$ pts。

然后就是最后一步优化了。

你注意到，其实这个二分的时候，折半的区间里，总是有一个区间不包含找到的那盏灯。

具体的假设我们找出来的第一盏是 $x$，目前区间 $x\in[l,r]$，那么显然的 $x\in[l,mid]$ 或者 $x\in[mid+1,r]$。

判断其中一边我们就可以确定另一盏灯在哪个区间里，所以我们只需要，刻意避开那盏灯判断另一个区间来二分，就可以做到不用确定相对位置直接二分通过本题了。

这个想法可能比较困难一点，吃一点经验积累？

实现比较困难。
## 代码
```cpp
#include<bits/stdc++.h>
namespace Hoks
{
    #define ls (p<<1)
    #define rs (ls|1)
    #define mid ((l+r)/2)
    #define int long long
    using namespace std;
    const int N=1e7+10,B=800,M=1e2+10,V=1e7,INF=0x3f3f3f3f;
    int n;
    namespace Fast_IO
    {
        static char buf[1000000],*paa=buf,*pd=buf,out[10000000];int length=0;
        // #define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
        inline int read()
        {
            int x(0),t(1);char fc(getchar());
            while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
            while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
            return x*t;
        }
        inline void flush(){fwrite(out,1,length,stdout);length=0;}
        inline void put(char c){if(length==9999999) flush();out[length++]=c;}
        inline void put(string s){for(char c:s) put(c);}
        inline void print(long long x)
        {
            if(x<0) put('-'),x=-x;
            if(x>9) print(x/10);
            put(x%10+'0');
        }
        inline bool chk(char c) { return !(c=='?'||c=='#'||c=='('||c==')'||c==':'||c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
        inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1&&c!=' '; }
        inline void rd(char s[],int&n)
        {
            s[++n]=getchar();
            while(chk(s[n])) s[n]=getchar();
            while(ck(s[n])) s[++n]=getchar();
            n--;
        }
    }
    using namespace Fast_IO;
    inline void rev(int l,int r){cout<<"1 "<<l<<" "<<r<<endl;}
    inline int ask(int l,int r){cout<<"2 "<<l<<" "<<r<<endl;cin>>l;return l;}
    inline int solve(int l,int r,int op)
    {
        int res=l;
        while(l<=r)
            if(ask(l,mid)==(op?(mid-l+1):0)) l=mid+1;
            else res=mid,r=mid-1;
        return res;
    }
    inline void solve()
    {
        cin>>n;rev(1,n);int w=ask(1,n);
        if(w==n-2)
        {
            int p1=solve(1,n,1),p2=solve(p1+1,n,1);
            cout<<"3 "<<p1<<" "<<p2<<endl;return;
        }
        if(w==n)
        {
            rev(1,n);
            int p1=solve(1,n,0),p2=solve(p1+1,n,0);
            cout<<"3 "<<p1<<" "<<p2<<endl;return;
        }int p1=solve(1,n,1);rev(1,n);
        int l=1,r=n,res=1;
        while(l<=r)
        {
            if(l==r)
            {
                if(l==p1) break;
                if(ask(l,r)) res=l;
                break;
            }
            if(p1>=l&&p1<=r)
            {
                if(mid==p1)
                {
                    if(mid+1<=r)
                    {
                        if(ask(mid+1,r)) res=mid+1,l=mid+2;
                        else r=mid;
                    }else
                    {
                        if(ask(l,mid-1)) res=mid-1,r=mid-2;
                        else l=mid;
                    }
                }
                else if(mid>p1)
                {
                    if(ask(mid,r)) res=mid,l=mid+1;
                    else r=mid-1;
                }
                else
                {
                    if(ask(l,mid)) res=mid,r=mid-1;
                    else l=mid+1;
                }
            }
            else
                if(ask(l,mid)==0) l=mid+1;
                else res=mid,r=mid-1;
        }cout<<"3 "<<min(res,p1)<<" "<<max(res,p1)<<endl;
    }
    inline void main()
    {
        int T=1;
        cin>>T;
        while(T--) solve();
        genshin:;flush();
    }
}
signed main()
{
    Hoks::main();return 0;
}
```
