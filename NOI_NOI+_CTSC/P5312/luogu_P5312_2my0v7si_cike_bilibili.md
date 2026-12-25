## LG 5312 [statement](https://www.luogu.com.cn/problem/P5312)

看到异或秒想 01trie，而且自带排序功能，发现任意时刻，序列可以看为已排序和未排序两部分拼接起来。

分别看四个操作：

先看三操作，记录一个全局异或值，每次一操作是异或上这个标记即可。

四操作，将当前处在缓存区的未排序部分放入 trie 中，二操作，分成字典树部分和缓存区部分分别统计每一位的出现次数即可，由于可能两次排序之间有异或操作，应该记录一个 $lst$ 表示上次排序时全局标记的值，查询时根据 $lst$ 决定左右。

时空均为复杂度 $O(n\log^2 V)$。


```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
inline int read(){
    int ans=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
       if(ch=='-')w=-1;
       ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
       ans=(ans<<1)+(ans<<3)+ch-'0';
       ch=getchar();
    }
    return w*ans;
}
int n,m;
int a[200005];
int L,R;//缓冲区的区间
int lst,Tag;
const int S=32;
struct node{
    int a[33];
    friend node operator+(const node a,const node b){
        node res;
        for(int i=1;i<=S;i++)res.a[i]=a.a[i]+b.a[i];
        return res;
    }
    friend node operator-(const node a,const node b){
        node res;
        for(int i=1;i<=S;i++)res.a[i]=a.a[i]-b.a[i];
        return res;
    }
};
node pre[200005];
int e[33];

void work(int x){
    for(int i=1;i<=S;i++)e[i]=(x&1),x>>=1;
}
node to(int x){
    node res;
    for(int i=1;i<=S;i++)res.a[i]=(x&1),x>>=1;
    return res;
}
int Root;
struct Tree{
    int ch[2];
    int sz;
    node p;
}tree[5000005];
int tim;
void insert(int &i,int cnt){
    if(!i)i=++tim;
    tree[i].sz++;
    for(int j=1;j<=S;j++)tree[i].p.a[j]+=e[j];
    if(!cnt)return;
    insert(tree[i].ch[e[cnt]],cnt-1);
}
node ask(int i,int k,int val,int cnt){//拆成前缀查询
    // cerr<<"*** "<<cnt<<' '<<val<<' '<<k<<' '<<tree[tree[i].ch[e[cnt]]].sz<<'\n';
    if(!cnt){
        node res;
        for(int j=1;j<=S;j++)res.a[j]=0;
        for(int j=1;j<=S;j++)res.a[j]+=(val&1)*k,val>>=1;
        return res;
    }
    if(tree[tree[i].ch[e[cnt]]].sz>=k)return ask(tree[i].ch[e[cnt]],k,val+e[cnt]*(1<<cnt-1),cnt-1);
    else return tree[tree[i].ch[e[cnt]]].p+ask(tree[i].ch[!e[cnt]],k-tree[tree[i].ch[e[cnt]]].sz,val+(!e[cnt])*(1<<cnt-1),cnt-1);
}
signed main(){
    n=read();
    for(int i=1;i<=n;i++)a[i]=read(),pre[i]=pre[i-1]+to(a[i]);
    L=1,R=n;
    m=read();
    while(m--){
        // cerr<<m<<'\n';
        int opt=read();
        if(opt==1){
            int x=read();
            a[++R]=x^Tag;
            if(R>L)pre[R]=pre[R-1]+to(a[R]);
            else pre[R]=to(a[R]);
        }
        if(opt==2){
            int l=read(),r=read();
            work(lst);
            // cerr<<m<<' '<<L<<'\n';
            if(r<L){
                
                node now=ask(Root,r,0,S)-ask(Root,l-1,0,S);
                ll ans=0;
                work(Tag);
                for(int i=1;i<=S;i++){
                    // cout<<now.a[i]<<' ';
                    if(!e[i])ans+=1ll*now.a[i]*(1<<i-1);
                    else ans+=1ll*(r-l+1-now.a[i])*(1<<i-1);
                }
                // cout<<'\n';
                cout<<ans<<'\n';
            }//完全在字典树上
            else if(l>=L){
                work(Tag);
                node now=pre[r];
                if(l>L)now=now-pre[l-1];
                ll ans=0;
                for(int i=1;i<=S;i++){
                    if(!e[i])ans+=1ll*now.a[i]*(1<<i-1);
                    else ans+=1ll*(r-l+1-now.a[i])*(1<<i-1);
                }
                cout<<ans<<'\n';
            }//完全在缓存区中
            else{
                node now=ask(Root,L-1,0,S)-ask(Root,l-1,0,S);
                ll ans=0;
                work(Tag);
                for(int i=1;i<=S;i++){
                    if(!e[i])ans+=1ll*now.a[i]*(1<<i-1);
                    else ans+=1ll*(L-l-now.a[i])*(1<<i-1);
                }
                now=pre[r];
                for(int i=1;i<=S;i++){
                    if(!e[i])ans+=1ll*now.a[i]*(1<<i-1);
                    else ans+=1ll*(r-L+1-now.a[i])*(1<<i-1);
                }
                cout<<ans<<'\n';
            }
        }
        if(opt==3){
            Tag^=read();
        }
        if(opt==4){
            while(L<=R){
                work(a[L]);
                insert(Root,S);
                ++L;
            }
            lst=Tag;
        }
    }
}
```
