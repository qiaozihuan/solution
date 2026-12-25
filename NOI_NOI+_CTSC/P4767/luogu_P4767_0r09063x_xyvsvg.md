这里提供一个斜率优化做法。

先将所有村庄排序。

设 $f_{p,i}$ 表示考虑到第 $p$ 个邮局，第 $i$ 个村庄时的答案。$g_{p,i}$ 表示考虑到第 $p$ 个邮局，第 $i$ 个村庄，且**第 $p$ 个邮局坐标与第 $i$ 个村庄坐标重合**的答案。

不妨设 $p_i$ 表示前 $i$ 个村庄的坐标和，则显然有转移：
$$g_{p,i}=\min\{f_{p-1,i}+(i-j)\cdot a_i-(p_i-p_j)\}$$
$$f_{p,i}=\min\{g_{p,j}-(i-j)\cdot a_j+(p_i-p_j)\}$$

你可能有疑问：根据小学数学知识，将邮局建在中位数应该是最优的，可是这个转移似乎并没有保证。无妨，假设这个转移没有从中位数转移，则一定存在一个不劣于此转移的答案，满足其从中位数转移，即这么转移并不影响最终答案。

去掉 $\min$ 符号，展开，移项，有：

$$f_{p-1,j}+p_j=g_{p,i}+j\cdot a_i-i\cdot a_i+p_i$$
$$g_{p,j}+j\cdot a_j=f_{p,i}+i\cdot a_j-p_i$$

直接套斜率优化板子即可，第一维可以滚动数组，且由于转移时的斜率是单调不减的，因此可以直接使用单调队列维护凸线，复杂度为 $O(PV)$。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> P;
#define x first
#define y second
signed main()
{
    int n,m;
    cin>>n>>m;
    vector<int>a(n+10),pref(n+10);
    for(int i=1;i<=n;++i)
        cin>>a[i];
    partial_sum(a.begin(),a.end(),pref.begin());
    const int inf=0x3f3f3f3f;
    vector<int>f_(n+10,inf);
    f_[0]=0;
    for(int d=1;d<=m;++d)
    {
        vector<int>f(n+10,inf),g(n+10,inf);
        f[0]=0;
        deque<P>qf,qg;
        qf.push_back({0,0});
        auto popf=[&](deque<P>&deq,int k)
        {
            while(deq.size()>1&&deq[1].y-deq[0].y<=k*(deq[1].x-deq[0].x))
                deq.pop_front();
        };
        auto pushb=[&](deque<P>&deq,const P p)
        {
            P q;
            while(deq.size()>1&&(q=deq[deq.size()-2],(p.y-deq.back().y)*(deq.back().x-q.x)<=(deq.back().y-q.y)*(p.x-deq.back().x)))
                deq.pop_back();
            deq.push_back(p);
        };
        for(int i=1;i<=n;++i)
        {
            pushb(qf,{i,f_[i]+pref[i]});
            popf(qf,a[i]);
            g[i]=qf.front().y+i*a[i]-a[i]*qf.front().x-pref[i];
            pushb(qg,{a[i],g[i]-pref[i]+i*a[i]});
            popf(qg,i);
            f[i]=qg.front().y-i*qg.front().x+pref[i];
        }
        swap(f_,f);
    }
    cout<<f_[n]<<endl;
    return 0;
}
```
