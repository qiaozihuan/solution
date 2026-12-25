## 题意

$n$ 行 $m$ 列的网格图，每个网格可以选择是否放棋子，要求两个边相邻的网格不能同时放棋子，第 $i$ 列恰好有 $a_i$ 个棋子，给出构造或报告无解。

## 做法

首先判掉 $a_i>\lfloor\frac{n+1}{2}\rfloor$ 的情况，显然无解。

当 $n$ 为偶数时，直接一列放在奇数行，相邻一列放在偶数行就好了。

当 $n$ 为奇数时，对于满足 $a_i=\frac{n+1}{2}$ 的 $i$，第 $i$ 列我们显然要全放在奇数行即 $1,3,\cdots,n$ 行。我们考虑满足上述条件的列中相邻两列之间的原图中的列怎么放，如果列数为奇数，像 $n$ 为偶数一样交替行放就行了，下面我们考虑列数为偶数怎么做。

我们手玩一下 $n=5,m=8,a=[3,2,2,2,2,2,2,3]$，可以得到以下结果。

```plain
10101001
01010010
10100101
01001010
10010101
```

我们可以发现：在原有的行交替过程的基础上，一些棋子处在了与原来不同的位置。具体而言，上例中若严格按照行交替进行，那么 $5$ 行（奇数行） $4$ 列的棋子应该在 $4$ 行（偶数行） $4$ 列。这样最终所有棋子不处于原来的位置且完全相反，上例 $7$ 列就是如此。

通俗讲，就是在原本要放在偶数行的棋子尽量放在奇数行，反之亦然，使得最终完全相反，从而满足构造要求。实际实现过程中，我们直接模拟上述过程，并在最终判断是否合法即可。

## 实现

:::success[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n,m;cin>>n>>m;
    if(n%2==0)
    {
        vector<string>ans(n,string(m,'0'));
        for(int i=0;i<m;i++)
        {
            int p;cin>>p;
            if(p>n/2) {cout<<"No\n";exit(0);}
            for(int cnt=0,j=(i&1);j<n&&cnt<p;j+=2,cnt++)
                ans[j][i]='1';
        }
        cout<<"Yes\n";
        for(int i=0;i<n;i++)
            cout<<ans[i]<<"\n";
    }
    else
    {
        vector<int>a(m);
        for(auto &i:a) cin>>i;
        if(any_of(a.begin(),a.end(),[&](const auto &x) {return x>(n+1)/2;})) {cout<<"No\n";exit(0);}
        int p=-1;
        for(int i=0;i<m;i++)
            if(a[i]==(n+1)/2) {p=i;break;}
        vector<string>ans(n,string(m,'0'));
        bool f=~p&&(p&1)?1:0;
        for(int i=0;i<m;i++,f^=1)
            if(a[i]==(n+1)/2)
            {
                for(int j=0;j<n;j+=2)
                    ans[j][i]='1';
                int r=i+1;
                while(r<m&&a[r]!=(n+1)/2) r++;
                if(r==m||(r-i)%2==0) {f=0;continue;}
                f=1;
                for(int j=i+1;j<r;j++,f^=1)
                {
                    int cnt=0;
                    for(int k=n-1-(f^1);k>=0&&cnt<a[j];k-=2,cnt++)
                        if(ans[k][j-1]=='0') ans[k][j]='1';
                        else break;
                    for(int k=f;k<n&&cnt<a[j];k+=2,cnt++)
                        if(ans[k][j-1]=='1'||ans[k][j]=='1') {cout<<"No\n";exit(0);}
                        else ans[k][j]='1';
                }
                for(int j=0;j<n;j+=2)
                    if(ans[j][r-1]=='1') {cout<<"No\n";exit(0);}
                i=r-1;
            }
            else
                for(int cnt=0,j=f;j<n,cnt<a[i];j+=2,cnt++)
                    ans[j][i]='1';
        cout<<"Yes\n";
        for(int i=0;i<n;i++)
            cout<<ans[i]<<"\n";
    }
}
```

:::
