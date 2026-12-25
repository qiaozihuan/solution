# Solution

显然决策点在于第二行的起始和终止位置，考虑最终统计答案时枚举起始位置，则问题转换为快速计算最优的终止位置。

设 $f_i$ 表示从 $(2,i)$ 走到 $(3,n)$ 的最小距离，$sum_{i,j}$ 表示第 $i$ 行前 $j$ 列的前缀和。当出现特殊帮助 $(l,r,w)$ 时，则根据是否继续经过后方特殊帮助，$f_{l\le i\le r}$ 有如下的转移：

$$
f_i=\max\begin{cases}
\max_{i\le j\le r}\Big((sum_{2,j}-sum_{2,i-1})+(sum_{3,n}-sum_{3,j-1})-w\Big)\\
f_{r+1}+(sum_{2,r}-sum_{2,i-1})-w
\end{cases}$$

注意到第一种转移之与 $a$ 相关，因此可以单独提前处理。将确定量提出后，所求即为 $\max_{l\le i\le j\le r}(sum_{2,j}-sum_{3,j-1}-w)$。先去除 $l\le i$ 的限制，对 $i$ 和特殊帮助扫描线，将特殊帮助按 $l$ 从小到大排序。当加入一个特殊帮助时，若将 $w$ 对 $l\le j\le r$ 进行区间最小值操作显然是麻烦的，但有更简单的操作方法：将 $w$ 记录在 $r$ 的位置，在线段树上区间 $(L,R)$ 维护 $\max_{L\le x\le R}(sum_{2,x}-sum_{3,x-1}-\min_{x\le y\le R}w_y)$，pushup 时合并是容易的。因此使用线段树单修区查即可计算第一种转移。

再考虑第二种转移。类似的，对 $i$ 和特殊帮助从大到小扫描线，set 维护所有跨越 $i$ 的特殊帮助对应的转移权值即可。

最后将第一行权值和 $f$ 拼接计算最大值即可。时间复杂度 $O(n\log n)$。

# Code

```c++
#include <bits/stdc++.h>
using namespace std;

namespace FastIO {
    #define IOSIZE 1000000
    char ibuf[IOSIZE]; char *p1=ibuf,*p2=ibuf;
    #define getchar() ((p1==p2)&&(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?EOF:(*p1++))
    inline int read() {
        int ans=0,f=1; char ch='l';
        while((ch<'0'||ch>'9')&&ch!='-') ch=getchar();
        if(ch=='-') f=-1,ch=getchar();
        while(ch>='0'&&ch<='9') ans=(ans<<3)+(ans<<1)+ch-'0',ch=getchar();
        return ans*f;
    }
}
using namespace FastIO;

char BEGIN;
namespace Cherry {
    const int N=5e5+5;
    const long long INF=1e18;
    int n,m;
    int a[3][N];
    long long sum[3][N],f[N];
    vector<int> L[N],R[N];
    multiset<long long> st;

    struct stu {
        int l,r,k;
    }p[N];

    struct Data { long long mxs,mxk,mx; };
    Data operator + (Data a,Data b) {
        Data c={max(a.mxs,b.mxs),max(a.mxk,b.mxk),max(a.mx,b.mx)};
        c.mx=max(c.mx,a.mxs+b.mxk);
        return c;
    }
    struct SegmentTree {
        Data tr[4*N];
        void build(int id,int l,int r) {
            if(l==r) return tr[id]={sum[1][l]-sum[2][l-1],-INF,sum[1][l]-sum[2][l-1]-INF},void();
            int mid=(l+r)/2;
            build(id*2,l,mid);
            build(id*2+1,mid+1,r);
            tr[id]=tr[id*2]+tr[id*2+1];
        }
        void modify(int id,int l,int r,int x,long long d) {
            if(l==r) {
                tr[id].mxk=max(tr[id].mxk,d);
                tr[id].mx=tr[id].mxs+tr[id].mxk;
                return;
            }
            int mid=(l+r)/2;
            if(x<=mid) modify(id*2,l,mid,x,d);
            else modify(id*2+1,mid+1,r,x,d);
            tr[id]=tr[id*2]+tr[id*2+1];
        }
        Data query(int id,int l,int r,int lt,int rt) {
            if(l>=lt&&r<=rt) return tr[id];
            int mid=(l+r)/2;
            if(rt<=mid) return query(id*2,l,mid,lt,rt);
            if(lt>mid) return query(id*2+1,mid+1,r,lt,rt);
            return query(id*2,l,mid,lt,rt)+query(id*2+1,mid+1,r,lt,rt);
        }
    }T;

    int main() {
        n=read(),m=read();
        for(int i=0;i<3;i++) {
            for(int j=1;j<=n;j++) {
                a[i][j]=read();
                sum[i][j]=sum[i][j-1]+a[i][j];
            }
        }
        for(int i=1;i<=m;i++) {
            p[i].l=read(),p[i].r=read(),p[i].k=read();
            L[p[i].l].push_back(i);
            R[p[i].r].push_back(i);
        }

        T.build(1,1,n); // 转移一
        for(int i=1;i<=n;i++) {
            for(auto x:L[i]) T.modify(1,1,n,p[x].r,-p[x].k);
            f[i]=T.query(1,1,n,i,n).mx+sum[2][n]-sum[1][i-1];
        }

        f[n+1]=-INF; // 转移二
        for(int i=n;i>=1;i--) {
            for(auto x:R[i]) st.insert(f[p[x].r+1]+sum[1][p[x].r]-p[x].k);
            for(auto x:L[i+1]) st.erase(st.find(f[p[x].r+1]+sum[1][p[x].r]-p[x].k));
            if(!st.empty()) f[i]=max(f[i],*st.rbegin()-sum[1][i-1]);
        }

        long long ans=-INF;
        for(int i=1;i<=n;i++) ans=max(ans,sum[0][i]+f[i]);
        printf("%lld\n",ans);

        return 0;
    }
}
char END;

int main() {
    clock_t begin=clock();
    Cherry::main();
    clock_t end=clock();
    fprintf(stderr,"Time: %.3lf/Limit s\n",(end-begin)/1000.0);
    fprintf(stderr,"Memory: %.3lf/Limit MB\n",abs(&BEGIN-&END)/1024.0/1024.0);

    return 0;
}
```
