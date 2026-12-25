显然，读入的每个数要先对 $C$ 取模，但这样就并不保证每个数不会出现多次了。

首先考虑没有删除操作怎么做？我们把统计答案的数对 $(x,y)$ 分为两类：

- $x+y<C$。
- $x+y\geq C$。

对于第二类，$x,y$ 取最大值和次大值即可。

对于第一类，考虑加入一个数 $y$ 的时候，找到在 $y$ 之前插入的数中，$<C-y$ 的最大数 $x$，然后考虑将答案与 $x+y$ 取 $\max$。

但是如果加个删除操作就没那么简单了。第二类可以用相同的方式维护，而第一类不太好做（以下配对只考虑第一类数对）。

如果考虑在删除一个数 $x$ 之后，把它后面的所有与 $x$ 配对的 $y$ 找到，然后一个一个把 $(x,y)$ 修改，复杂度会退化成 $\Theta(n^2\log n)$。

容易发现一个数 $x$ 最多与一个其他的数 $y$ 造成贡献。所以在插入一个数 $y$ 的时候，如果它将与 $x$ 配对，且 $x$ 已经跟 $z$ 有配对，则若 $y>z$，把 $(x,z)$ 删掉，然后加上 $(x,y)$ 即可。这样删除操作也只会修改 $\Theta(1)$ 个数对。

容易用 `map` 和 `multiset` 维护这些过程，总复杂度 $\Theta(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
map<int,int>mp;
multiset<int>st,rs;
int Q,C,lstans;
void insert(int x){
    auto it=st.lower_bound((C-x)%C);
    if (it!=st.begin()){
        int y=*(--it);
        if (!mp.count(y)||mp[y]<x){
            if (mp.count(y)){
                int z=mp[y];
                rs.erase(rs.find((y+z)%C));
                mp.erase(z);
            }
            mp[y]=x,mp[x]=y;
            rs.insert((x+y)%C);
        }
    }
    st.insert(x);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>Q>>C;
    while (Q--){
        int op,x;
        cin>>op>>x;
        x=(x^lstans)%C;
        if (op==1)
            insert(x);
        else{
            if (!mp.count(x))
                st.erase(st.find(x));
            else{
                int y=mp[x];
                st.erase(st.find(x));
                st.erase(st.find(y));
                if (st.find(x)==st.end()||st.find(y)==st.end()){
                    rs.erase(rs.find((x+y)%C));
                    mp.erase(x),mp.erase(y);
                }
                insert(y);
            }
        }
        if (st.size()<2){
            lstans=0;
            cout<<"EE\n";
        }
        else{
            int y=*st.rbegin();
            st.erase(st.find(y));
            lstans=(y+*st.rbegin())%C;
            st.insert(y);
            if (st.find(0)!=st.end())
                lstans=max(lstans,y);
            if (rs.size())
                lstans=max(lstans,*rs.rbegin());
            cout<<lstans<<'\n';
        }
    }
    return 0;
}
```
