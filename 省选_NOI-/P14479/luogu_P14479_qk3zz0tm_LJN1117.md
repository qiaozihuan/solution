同学的做法可以轻松的被卡成 $O(n^2q)$，但是赛时却过了，主播的 $O(qn\log n)$ 只有52分。

记 $dp_w$ 为权值为 $w$ 时对应的最短前缀长度，每次转移的时候预先把每个元素的位置按顺序存进桶里，那么转移的时候对位置 $i$ 的数 $a_i$ 至少需要一个位置大于 $\max(i \times 2,i+dp_w)$ 的 $a_i$ 和它匹配，在桶上维护一个单调增的指针即可，这么做是 $O(qn\log n)$ 的。

然后赛时只想到这就摆了。显然有个剪枝，如果发现 $i$ 对应的最小长度不小于 $dp_{w+1}$ 就停下来，感觉是均摊 $O(nq)$ 的。

code：

```cpp
#include<bits/stdc++.h>
#define int long long
#define maxn 1000100

using namespace std;

int n,q;
int a[maxn];

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>q;
    for(int i=0;i<n;i++) cin>>a[i];
    while(q--){
        int l,r;cin>>l>>r;
        int n_prime=r-l+1;
        unordered_map<int,vector<int>> pos;
        for(int i=l-1;i<r;i++){
            int x=i-(l-1)+1,v=a[i];
            pos[v].push_back(x);
        }
        int m=n_prime/2;
        vector<bool> c(m+1,false);
        for(auto& [v,vec]:pos){
            int k=vec.size();
            for(int i=0;i<k;i++){
                int p_i=vec[i];
                int low=max(2*p_i,p_i+1);
                int high=n_prime;
                if(low>high) continue;
                auto it=lower_bound(vec.begin()+i+1,vec.end(),low);
                while(it!=vec.end() && *it<=high){
                    int p_j=*it;int s=p_j-p_i;
                    if(s<=m) c[s]=true;++it;
                }
            }
        }
        vector<int> maxxval(m+1,0);
        maxxval[0]=0;
        int ans=0;
        for(int s=1;s<=n_prime;s++){
            int x=s/2;
            x=min(x,m);
            int dp_s=maxxval[x];
            if(s<=m){int val=dp_s+(c[s]?1:0);maxxval[s]=(s==0)?val:max(maxxval[s-1],val);}
            if(s==n_prime) ans=dp_s;
        }
        cout<<ans<<"\n";
    }
    return 0;
}
```

当然了，同学的代码也附一下，我觉得他是 $O(n^2q)$ 的，可是他自己说自己能证明自己的复杂度是 $O(nq)$。
欢迎万能的谷友证明一下他的复杂度。

```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
const int N = 1e6+5;
int n,q;
int a[N];
bool ck(int l,int md,int r){
    for(int i=l,j=md+1;i<=md;i++,j++)
        if(a[i]==a[j])
            return 1;
    return 0;
}
int fen(int l,int r){
    if(l==r)
        return 0;
    int mid=(l+r)>>1;
    int cnt=0;
    int k=(r+l-1)>>1;
    for(int i=k;i>=l;i--){
        bool v=ck(l,i,(i<<1)-l+1);
        // cnt=max(cnt,fen(l,i)+v);
        if(v)
            return fen(l,i)+v;
    }
    return fen(l,k);
}
int read(){
    int res=0;
    char c=getchar();
    while(!isdigit(c))
        c=getchar();
    while(isdigit(c)){
        res=(res<<3)+(res<<1)+(c^48);
        c=getchar();
    }
    return res;
}
signed main(){
    // ios::sync_with_stdio(0);
    // cin.tie(0);
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    n=read();
    q=read();
    for(int i=1;i<=n;i++)
        a[i]=read();
    while(q--){
        int l,r;
        // cin>>l>>r;
        l=read();
        r=read();
        printf("%d\n",fen(l,r));
        // cout<<fen(l,r)<<endl;
    }
    return 0;
}
```
