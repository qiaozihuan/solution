考虑贪心。  
$a$ 的顺序对答案没有影响，先给 $a$ 从小到大排序。  
设当前选出的子集的和为 $u$，从大到小枚举 $a$，如果 $u+2^{a_i}>k$ 令 $ans\leftarrow u+2^{a_i}$，否则 $u\leftarrow u+2^{a_i}$ 最后的 $ans$ 即为答案。   
但是这里的 $2^{a_i}$ 和 $k$ 都特别大，就算开 __int65535 都存不下。  
考虑按位处理，不难发现 $2^{a_i}>\sum_{j=1}^{m}[p_j<a_i]2^{p_j}$。当 $u=\sum_{j=1}^{m}[a_i \leqslant p_j]2^{p_j}$ 时，$u+2^{a_i}>k$，设 $l=\sum_{j=1}^{m}[a_i \leqslant p_j]2^{p_j},v=\frac{l-u}{2^{a_i}}$。  
从大到小枚举 $a$，当 $v=0$ 时，令 $ans\leftarrow (\sum_{j=1}^{m}[a_i \leqslant p_j]2^{p_j})+2^{a_i}$，当 $v$ 大于 $n$ 说明不会再有 $v=0$ 的时候，直接返回 $ans$，$v$ 的维护参考[ p3188](https://www.luogu.com.cn/problem/solution/P3188)。

时间复杂度 $O(nq)$ 预期 40pts。

考虑优化。
双指针 $i$ 指 $a$，$j$ 指 $p$。当 $a_i>p_j$ 时令 $ans\leftarrow(\sum_{j=1}^{m}[a_i \leqslant p_j]2^{p_j})+2^{a_i},i\leftarrow i-1
$，否则选一个最大的 $o$ 使得 $\sum^{i}_{q=o}2^{a_q}=2^{p_j}$ 令 $u\leftarrow\sum^{i}_{q=o}2^{a_q}+u,i\leftarrow o-1,j\leftarrow j-1$，找不到就返回 $ans$ 做为答案，这样就能保证当 $a_i>p_j$ 时 $u=\sum_{j=1}^{m}[a_i \leqslant p_j]2^{p_j}$。  
设 $st_{i,j}$ 表示 $\sum^{i}_{q={st_{i,j}}}2^{a_q}=2^{i+j}$，转移：   

$$st_{i,j} = \begin{cases} j=0 & st_{i,j}=i-1 \\ j\ne0 & st_{i,j}=st_{st_{i,j-1},j-1} \end{cases}$$

不难发现 $j<\log n$，不然一定无解。  
$o=st_{i,a_i-q_j}$ 这样 $o$ 可以 $O(1)$ 查询，$O(n\log n)$ 处理。  
时间复杂度 $O(n\log n+\sum m)$ 足以通过本题。
$%实在找不到哪里空格有问题了，能麻烦管理私一下吗？qwq$
# code： 
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+7,MOD=998244353;
long long n,m,i,j,k,a[N],q,st[N][20],ecm[N],p[N],hx[N],cut;
int main()
{
    cin>>n>>q;
    for(i=0;i<n;i++) cin>>a[i];
    ecm[0]=1;
    a[n]=11451444444;
    for(i=1;i<N;i++) ecm[i]=(ecm[i-1]*2)%MOD;
    for(i=0;i<N;i++) for(j=0;j<20;j++) st[i][j]=-1;
    for(i=0;i<N;i++) st[i][0]=1;
	sort(a,a+n);
    for(i=0;i<=n;i++)
    {
        for(;cut<a[i]&&cut<N;cut++) hx[cut]=i-1;
    }
    for(i=0;i<n;i++)
    {
        for(j=1;j<20;j++)
        {
            if(a[i]-a[i-st[i][j-1]]+j-1>=20)
            {
                st[i][j]=-1;continue;
            }
			if(st[i][j-1]==-1)
			{
				st[i][j]=-1;continue;
			}
			if(i-st[i][j-1]<0)
			{
				st[i][j]=-1;continue;
			}
            if(st[i-st[i][j-1]][a[i]-a[i-st[i][j-1]]+j-1]==-1)
            {
                st[i][j]=-1;continue;
            }
            else
            {
                st[i][j]=st[i][j-1]+st[i-st[i][j-1]][a[i]-a[i-st[i][j-1]]+j-1];
            }
        }
    }
	a[n]=-1;
    for(;q>0;q--)
    {
        cin>>m;
        for(i=0;i<m;i++)
        {
            cin>>p[i];
        }
        cut=n-1;
        long long ans=0,as=-1;
        for(i=0;cut>=0&&i<m;i++)
        {
            if(a[cut]>p[i])
            {
				cut=hx[p[i]];
                as=a[cut+1];
                i--;
                continue;
            }
            if(p[i]-a[cut]>=20)
            {
                break;
            }
            else if(st[cut][p[i]-a[cut]]==-1)
            {
                break;
            }
            else
            {
                cut-=st[cut][p[i]-a[cut]];
            }
        }
        if(i==m)
        {
            for(i=0;i<m;i++)
            {
                ans+=ecm[p[i]];
                ans%=MOD;
            }
            cout<<ans<<"\n";continue;
        }
        if(as==-1)
        {
            cout<<-1<<"\n";continue;
        }
        else
        {
            for(i=0;i<m;i++)
            {
                if(as>p[i]) break;
                ans+=ecm[p[i]];
                ans%=MOD;
            }
            cout<<(ans+ecm[as])%MOD<<"\n";continue;
        }
    }
}
```
