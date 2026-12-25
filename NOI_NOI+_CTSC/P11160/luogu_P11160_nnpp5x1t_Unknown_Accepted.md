集训时发现这道题还能写题解，水一篇。

我们先忽略操作三，看看子任务二的分怎么拿。

容易发现我们可以直接从低位到高位建树，前两个操作非常简单，直接在 Trie 树插入，第四个操作就是尽量走和 $x$ 的低位一样的，走不了了就直接返回，这是 $16$ 分代码：
:::info[$16$ 分代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=500005,B=32;
int c[N*B][2],s[N*B],t[N*B];
int rt=1,tot=1;
void psp(int u){
    s[u]=s[c[u][0]]+s[c[u][1]];
}
void insert(int x){
    int u=rt;
    for(int i=0;i<B;i++){
        s[u]++;
        int v=c[u][x&1];
        if(!v)v=c[u][x&1]=++tot;
        u=v;
        x>>=1;
    }
    s[u]++;
}
void erase(int x){
    int u=rt;
    for(int i=0;i<B;i++){
        s[u]--;
        u=c[u][x&1];
        x>>=1;
    }
    s[u]--;
}
int query(int x){
    int u=rt;
    int ans=0;
    for(int i=0;i<=B;i++){
        if(i==B){
            ans=B;
            break;
        }
        int v=c[u][x&1];
        if(!s[v]){
            ans=i;
            break;
        }
        u=v;
        x>>=1;
    }
    return ans;
}
signed main(){
    int q;
    cin>>q;
    while(q--){
        int p,x;
        cin>>p>>x;
        if(p==1){
            insert(x);
        }else if(p==2){
            erase(x);
        }else if(p==3){
            int k,v;
            cin>>k>>v;
            ;
        }else{
            cout<<(1ll<<query(x))<<"\n";
        }
    }
    return 0;
}
```
:::
接下来考虑操作三。  

根据操作四的思路，我们可以得知被操作的数结尾的点一定都在从 $x$ 走了低 $k$ 位后所在节点的子树内。

接下来我们把增量 $v$ 分为低 $k$ 位和高位。

对于低 $k$ 位，所产生的效果就是把这个子树移动到另一个地方，这里合并一下即可；另一个效果是向高位产生可能的进位。  

接下来考虑高位，我们直接在树上打一个 $+t$ 的标记。下放标记时，如果当前标记是偶数，那么直接向两个子节点下放 $\dfrac{t}{2}$ 的标记；否则交换子结点，然后向**新**左儿子下放 $\dfrac{t+1}{2}$，向**新**右儿子下放 $\dfrac{t-1}{2}$。

合并的时候还要注意，因为我们是移动子树，所以对于旧子树根和新子树根的所有祖先都要做 `pushup`。

接下来是满分代码。
:::success[满分代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=500005,B=32;
int c[N*B][2],s[N*B],t[N*B],dep[N*B];
int rt=1,tot=1;
void psp(int u){
    s[u]=s[c[u][0]]+s[c[u][1]];
}
void adt(int u,int w){
    t[u]+=w;
}
void psd(int u){
    if(!t[u])return;
    if(t[u]&1)swap(c[u][0],c[u][1]),adt(c[u][0],1);
    adt(c[u][0],t[u]>>1);
    adt(c[u][1],t[u]>>1);
    t[u]=0;
}
void insert(int x){
    int u=rt;
    for(int i=0;i<B;i++){
        s[u]++;
        psd(u);
        int v=c[u][x&1];
        if(!v)v=c[u][x&1]=++tot,dep[v]=dep[u]+1;
        u=v;
        x>>=1;
    }
    s[u]++;
}
void erase(int x){
    int u=rt;
    for(int i=0;i<B;i++){
        s[u]--;
        psd(u);
        u=c[u][x&1];
        x>>=1;
    }
    s[u]--;
}
int query(int x){
    int u=rt;
    int ans=0;
    for(int i=0;i<=B;i++){
        if(i==B){
            ans=B;
            break;
        }
        psd(u);
        int v=c[u][x&1];
        if(!s[v]){
            ans=i;
            break;
        }
        u=v;
        x>>=1;
    }
    return ans;
}
int merge(int x,int y){
    if(!x||!y)return x|y;
    if(dep[x]==B){
        s[x]+=s[y];
        return x;
    }
    psd(x);psd(y);
    c[x][0]=merge(c[x][0],c[y][0]);
    c[x][1]=merge(c[x][1],c[y][1]);
    psp(x);
	return x;
}
void add(int x,int k,int v){
    if(k==0){
        adt(rt,v);
        return;
    }
    int og=rt,ng=rt;
    vector<int> po,pn;
    for(int i=0;i<k;i++){
        psd(og);
        po.push_back(og);
        int d=c[og][(x>>i)&1];
        if(!d)return;
        og=d;
    }
    for(int i=0;i<k;i++){
        psd(ng);
        pn.push_back(ng);
        int d=c[ng][((x+v)>>i)&1];
        if(!d)c[ng][((x+v)>>i)&1]=d=++tot,dep[d]=dep[ng]+1;
        ng=d;
    }
    x=x&((1<<k)-1);
    int w=(x+v)>>k;
    adt(og,w);
    if(ng==og)return;
    merge(ng,og);
    c[po.back()][(x>>(k-1))&1]=0;
    reverse(po.begin(),po.end());
    reverse(pn.begin(),pn.end());
    for(int i:po){
        psp(i);
    }
    for(int i:pn){
        psp(i);
    }
}
signed main(){
    int q;
    cin>>q;
    while(q--){
        int p,x;
        cin>>p>>x;
        if(p==1){
            insert(x);
        }else if(p==2){
            erase(x);
        }else if(p==3){
            int k,v;
            cin>>k>>v;
            add(x,k,v);
        }else{
            cout<<(1ll<<query(x))<<"\n";
        }
    }
    return 0;
}
```

:::
