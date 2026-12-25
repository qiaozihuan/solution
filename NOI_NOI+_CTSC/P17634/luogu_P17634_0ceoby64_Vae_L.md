无聊。

容易设 $dp_{i}$ 表示到 $i$ 的答案，设区间 $l$ 到 $r$ 的极差为 $f(l,r)$，则易得转移 $dp_{i}=\min\limits_{j=0}^{i-k} \max(f(j+1,i),dp_{j})$。

观察单调性，容易发现固定 $r$ 后 $f(l,r)$ 随 $l$ 的右移不增，即 $f(l,r) \le f(l-1,r)$。

固定 $r$ 后考虑转移点，若 $x<y$ 并且 $dp_{y} \le dp_{x}$，则由前文得 $f(y,r) \le f(x,r)$，则此时 $x$ 一定不会作为转移点。

于是转移点需要满足对于 $x<y$，$dp_{x}<=dp_{y}$，此时有用的 $dp$ 值单调不降，用单调栈维护一下就好了。

回到转移式，此时 $f$ 单调不增，$dp$ 单调不降，于是在函数相交处的左右整点取到最小值，对区间极差的维护代码中用 st 表实现。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mxn=1e6+10;
const int INF=0x3f3f3f3f;
int n,k;
int a[mxn],f[mxn];
int lg[mxn];
int stmn[20][mxn],stmx[20][mxn];
inline int askmn(int l,int r)
{
    int len=r-l+1;
    int k2=lg[len];
    return min(stmn[k2][r],stmn[k2][l+(1<<k2)-1]);
}
inline int askmx(int l,int r)
{
    int len=r-l+1;
    int k2=lg[len];
    return max(stmx[k2][r],stmx[k2][l+(1<<k2)-1]);
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n>>k;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
    for(int i=1;i<=n;i++) f[i]=INF;
    deque<int>dq;
    for(int i=1;i<=n;i++)
    {
        if(i>k) a[i]^=f[i-1];
        stmn[0][i]=stmx[0][i]=a[i];
        for(int kk=1;(1<<kk)<=i;kk++)
        {
            stmn[kk][i]=min(stmn[kk-1][i],stmn[kk-1][i-(1<<(kk-1))]);
            stmx[kk][i]=max(stmx[kk-1][i],stmx[kk-1][i-(1<<(kk-1))]);
        }
        if(i<k)
        {
            cout<<"0\n";
            f[i]=INF;
            continue;
        }
        int nj=i-k;
        while(!dq.empty()&&f[nj]<=f[dq.back()]) dq.pop_back();
        dq.push_back(nj);
        auto h=[&](int j)->int
        {
            int l=j+1,r=i;
            int g=askmx(l,r)-askmn(l,r);
            return max(f[j],g);
        };
        while(dq.size()>=2)
        {
            int j1=dq[0],j2=dq[1];
            int v1=h(j1);
            int v2=h(j2);
            if(v2<=v1) dq.pop_front();
            else break;
        }
        f[i]=h(dq.front());
        cout<<f[i]<<'\n';
    }
    return 0;
}
