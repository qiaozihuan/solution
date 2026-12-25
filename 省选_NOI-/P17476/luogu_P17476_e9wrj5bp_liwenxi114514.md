这道题，还好吧。

#### 题意：

给你一棵字典树和一个字符串，每次查询一个子串再这棵字典树上的失配次数和最终位置。每次失配就会跳过这个字符并回到根节点重新匹配。

#### 思路：

发现我们只要求出往后匹配到哪里的时候会失配就可以很好的求解答案。于是我们用桶维护字典树上的前缀哈希值。对于字符串的每个位置 $i$ 我们用二分求出它往后一步能匹配到哪里，询问就可以暴力往后跳了。显然这个往后跳的操作可以倍增，于是我们把预处理的东西修改以下，变成从 $i$ 开始跳 $2^j$ 次会跳到哪里。对于终点，我们只需要在前缀哈希值的桶里存一下这个哈希值对应字典树上的点编号即可。记得双模哈希，代码如下：
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int T,n,m,q,hs[100005],hs2[100005],f[100005][20],qp[100005],qp2[100005];
unordered_map<int,int> vis;
vector<pair<int,char> > v[100005];//0开始
string s;
int son[100005][30];
const int mod=1e9+9,B=131,mod2=1e9+7,B2=13337;
inline int get_hash(int l,int r,int *hs,int *qp,int mod){
    return (hs[r]-hs[l-1]*qp[r-l+1]%mod+mod)%mod;
}
inline bool check(int l,int r){
    int hsh=get_hash(l,r,hs,qp,mod),hsh2=get_hash(l,r,hs2,qp2,mod2);
    if(vis.find((hsh<<32)|hsh2)!=vis.end()){
        return 1;
    }
    return 0;
}
inline void dfs(int x,int hash,int hash2,int len){
    vis[(hash<<32)|hash2]=x;
    for(auto i:v[x]){
        int y=i.first;
        char c=i.second;
        dfs(y,(hash*B%mod+(c-'a'+1))%mod,(hash2*B2%mod2+(c-'a'+1))%mod2,len+1);
    }
}
inline int query(int x,int k,int m){
    if(x==m+1){
        return k;
    }
    return query(x+1,son[k][s[x]-'a'],m);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>T;
    while(T--){
        cin>>n>>m>>q;
        for(int i=0;i<=m+2;i++){
            for(int j=0;j<=27;j++){
                if(j<20){
                    f[i][j]=0;
                }
                son[i][j]=0;
            }
        }
        for(int i=0;i<=n;i++){
            v[i].clear();
        }
        vis.clear();
        for(int i=1;i<=n;i++){
            int x;
            char ch;
            cin>>x>>ch;
            v[x].push_back({i,ch});
            son[x][ch-'a']=i;
        }
        dfs(0,0,0,0);
        cin>>s;
        s=" "+s;
        qp[0]=1;
        qp2[0]=1;
        for(int i=1;i<=m;i++){
            qp[i]=qp[i-1]*B%mod;
            qp2[i]=qp2[i-1]*B2%mod2;
            hs[i]=(hs[i-1]*B%mod+(s[i]-'a'+1))%mod;
            hs2[i]=(hs2[i-1]*B2%mod2+(s[i]-'a'+1))%mod2;
        }
        for(int i=1;i<=m;i++){
            int l=i-1,r=m+1;
            while(l+1<r){
                int mid=(l+r)>>1;
                if(check(i,mid)){
                    l=mid;
                }else{
                    r=mid;
                }
            }
            f[i][0]=l+2;
        }
        for(int j=1;j<=18;j++){
            for(int i=1;i<=m;i++){
                f[i][j]=f[f[i][j-1]][j-1];
            }
        }
        while(q--){
            int l,r;
            cin>>l>>r;
            int sum=0,x=l;
            for(int i=18;i>=0;i--){
                if(f[x][i]&&f[x][i]<=r+1){
                    x=f[x][i];
                    sum+=(1<<i);
                }
            }
            if(x>r){
                cout<<sum<<" "<<0<<"\n";
                continue;
            }
            cout<<sum<<" ";
            int hsh=get_hash(x,r,hs,qp,mod),hsh2=get_hash(x,r,hs2,qp2,mod2);
            cout<<vis[(hsh<<32)|hsh2]<<"\n";
        }
    }
    return 0;
}
```
