> 在太阳西斜的这个世界里，置身天上之森。等这场战争结束之后，不归之人与望眼欲穿的众人， 人人本着正义之名，长存不灭的过去、逐渐消逝的未来。我回来了，纵使日薄西山，**即便看不到未来**，此时此刻的光辉，盼君勿忘。————世界上最幸福的女孩

修正了新珂学家无法抢到 Ynoi 题解的 bug。~~虽然 4118 有我的题解~~。

看起来不好直接用 $\log$ 数据结构维护的询问，考虑使用扫描线。

思考新加入一个点的影响。

找到上下 $11$ 个权值，分别将无法保持极长的旧贡献删去，再加入新贡献。显然，加入一个点的影响肯定不会跨过该权值的上一次出现。 

每个长度开个树状数组。枚举时间戳，将对应长度的树状数组进行时间戳的区间修改。

上下 $11$ 的原因是将原本大于 $10$ 的连续段全部归到极长 $11$，防止影响计算。

举个例子。

![](https://cdn.luogu.com.cn/upload/image_hosting/1fbetnfe.png)

这题跟 p5070 的区别在于 $a_i$ 很大。这个解决很简单，将没出现权值的连续段压成一个值即可。

```
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int a[N],ans[N][11],len,b[N],gty[N],lst[N<<1];
bool vis[N<<1];
struct st{
    int l,r,id;
}ask[N];
struct node{
    int x,pos;
}t[35];
int n,m;
struct Tree{
    int c[N];
    inline void clear(){memset(c,0,(n+5)*sizeof(int));}
    inline int lowbit(int x){return x&-x;}
    inline void change(int x,int k){for (;x<=n;x+=lowbit(x)) c[x]+=k;}
    inline void change(int x,int y,int k){change(x,k);change(y+1,-k);}
    inline int gbc(int x){int ret=0;for (;x;x-=lowbit(x)) ret+=c[x];return ret;}
}tr[11];
inline bool cmp1(st q,st w){return q.r<w.r;}
inline bool cmp2(node q,node w){return q.pos>w.pos;}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    int T;cin>>T;
    while (T--){
        cin>>n>>m;
        for (int i=1;i<=n;i++) cin>>a[i],b[i]=a[i];
        sort(b+1,b+n+1);
        int len=unique(b+1,b+n+1)-b-1;
        gty[1]=1;
        for (int i=2;i<=len;i++) gty[i]=gty[i-1]+(b[i]-b[i-1]>1)+1;
        for (int i=1;i<=n;i++) a[i]=gty[lower_bound(b+1,b+len+1,a[i])-b];
        for (int i=1;i<=m;i++) cin>>ask[i].l>>ask[i].r,ask[i].id=i;
        sort(ask+1,ask+m+1,cmp1);
        for (int i=1;i<=10;i++) tr[i].clear();
        memset(ans,0,sizeof(ans));
        memset(vis,0,sizeof(vis));
        memset(lst,0,sizeof(lst));
        int qtot=1;
        for (int i=1;i<=n;i++){
            int L=a[i],R=a[i],ll=max(1,a[i]-11),rr=min(a[i]+11,2000000);
            t[len=1]={a[i],i};
            for (int j=ll;j<=rr;j++) vis[j]=0,t[++len]={j,lst[j]};
            sort(t+1,t+len+1,cmp2);
            for (int j=1;t[j].pos>lst[a[i]];j++){
                vis[t[j].x]=1;
                while (L>ll&&vis[L-1]) L--;
                while (R<rr&&vis[R+1]) R++;
                if (a[i]-L<=10) tr[a[i]-L].change(t[j+1].pos+1,t[j].pos,-1);
                if (R-a[i]<=10) tr[R-a[i]].change(t[j+1].pos+1,t[j].pos,-1);
                if (R-L+1<=10) tr[R-L+1].change(t[j+1].pos+1,t[j].pos,1);
            }
            lst[a[i]]=i;
            while (qtot<=m&&ask[qtot].r==i){
                for (int j=1;j<=10;j++) ans[ask[qtot].id][j]=tr[j].gbc(ask[qtot].l);
                qtot++;
            }
        }
        for (int i=1;i<=m;i++){
            for (int j=1;j<=10;j++) cout<<ans[i][j]%10;
            cout<<'\n';
        }
    }
    return 0;
}
```
