验题人题解。

---

依次确定 $a_1, a_2, \cdots, a_{n-1}$ 的值，然后 $a_n$ 可以直接确定。

因为 $20 = \sqrt{400}$，将值域上每 $20$ 个数分一组，相同组内的问相同次数（即 $a_i \in [1, 20]$ 重复问 $0$ 次，$a_i \in [21, 40]$ 重复问 $1$ 次，以此类推），根据交互库的回复可以确定 $a_i$ 在哪个组中。

确定 $a_i$ 在某 $20$ 个数中之后用相同方法可以问出 $a_i$，共使用 $2n - 2$ 次操作。将问 $i-1$ 的 $20$ 个数与问 $i$ 的 $20$ 组合起来询问：是若 $a_{i-1} \in [k, k+19]$，在询问 $a_i$ 的 $20$ 组同时，重复问 $20$ 个 $a_{i-1} = k$，$21$ 个 $a_{i-1} = k+1$，以此类推。交互库的回答模 $20$ 和减 $20$ 可以分离出两类询问的答案。于是只需要 $n$ 次询问。

经过计算上述方法恰好用满单组询问 $20n$ 个的限制，可以通过。

以下代码实现更精细，跑得更快。

```cpp
#include<iostream>
#include<vector>
#include<math.h>

using namespace std;

static inline int query(const vector<pair<int,int>>&vec){
    if(vec.empty())
        return 0;
    cout<<"? "<<vec.size();
    for(auto p:vec)
        cout<<' '<<p.first<<' '<<p.second;
    cout<<endl;
    int x;
    cin>>x;
    if(x==-1)
        exit(0);
    return x;
}

int n;
int a[405];
bool vis[405];
vector<int>vec[405];

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n;
    vector<int>las;
    for(int p=1;p<=n;++p){
        // int B=20;
        int B=(int)ceil(sqrt(n-p+2));
        for(int i=0;i<B;++i)
            vec[i].clear();
        vector<pair<int,int>>qs;
        for(int i=1,j=0;i<=n;++i){
            if(vis[i])
                continue;
            int c=(j++)/B;
            qs.insert(qs.end(),c,{p,i});
            vec[c].push_back(i);
        }
        for(int i=0;i<(int)las.size();++i)
            qs.insert(qs.end(),i*B,{p-1,las[i]});
        int ret=query(qs);
        if(p>1){
            a[p-1]=las[ret/B];
            vis[a[p-1]]=true;
        }
        las=vec[ret%B];
    }
    for(int i=1;i<=n;++i)
        if(!vis[i])
            a[n]=i;
    cout<<'!';
    for(int i=1;i<=n;++i)
        cout<<' '<<a[i];
    cout<<endl;
    return 0;
}
```
