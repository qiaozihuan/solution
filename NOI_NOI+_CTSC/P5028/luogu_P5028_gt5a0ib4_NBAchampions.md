这个题目需要的是求出两两字符串之间的最大公共子串长度，因为 $n$ 很小，没什么好说的，把所有的串用特殊字符连在一起之后先跑一遍后缀数组，并且要求出 $height$ 数组。

然后跑完了之后，对于一个后缀，它会属于一个字符串，然后对于其他的字符串求出排名最靠近它的后缀，两边都要统计，然后直接利用 $height$ 数组去算就可以了，答案要取 $\max$。

最后由于一个诡异的空间限制，你是不能无脑 RMQ 求公共前缀的，你应该在扫的时候就可以求出来。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define N 2001114
int col,c[N],n,a[N],sa[N],id[N],rk[N],rak[N],cnt[N],h[N],m,p,tot,lg[N],bk[114],ans[114][514];
signed main(){
    cin>>col;
    rep(i,1,col){
        string s;cin>>s;
        int l=s.size();
        rep(j,0,l-1)a[++n]=s[j]-'a'+1,c[n]=i;
        if(i!=col)a[++n]=26+i;
    }
    m=128;
    rep(i,1,n)rk[i]=a[i],cnt[rk[i]]++;
    rep(i,1,m)cnt[i]+=cnt[i-1];
    rep(i,1,n)sa[cnt[rk[i]]--]=i;
    for(int w=1;w<=n;w<<=1,m=p){
        p=0;tot=0;
        rep(i,n-w+1,n)id[++tot]=i;
        rep(i,1,n)if(sa[i]>w)id[++tot]=sa[i]-w;
        rep(i,1,m)cnt[i]=0;
        rep(i,1,n)cnt[rk[i]]++;
        rep(i,1,m)cnt[i]+=cnt[i-1];
        per(i,n,1)sa[cnt[rk[id[i]]]--]=id[i];
        rep(i,1,n)rak[i]=rk[i];
        rep(i,1,n){
            if(rak[sa[i]]==rak[sa[i-1]]&&rak[sa[i]+w]==rak[sa[i-1]+w])rk[sa[i]]=p;
            else rk[sa[i]]=++p;
        }
        if(p==n)break;
    }
    int hi=0;
    rep(i,1,n){
        if(rk[i]==1)continue;
        hi=max(0,hi-1);
        while(i+hi<=n&&sa[rk[i]-1]+hi<=n&&a[i+hi]==a[sa[rk[i]-1]+hi])hi++;
        h[rk[i]]=hi;
    }
    lg[0]=-1;rep(i,1,n)lg[i]=lg[i>>1]+1;
    rep(i,1,n){
        if(!c[sa[i]])continue;
        rep(id,1,col){
            if(!bk[id])continue;
            ans[id][c[sa[i]]]=max(ans[id][c[sa[i]]],bk[id]);
            ans[c[sa[i]]][id]=max(ans[c[sa[i]]][id],bk[id]);
        }
        bk[c[sa[i]]]=h[i+1];
        rep(id,1,col)bk[id]=min(bk[id],h[i+1]);
    }
    memset(bk,0,sizeof(bk));
    per(i,n,1){
        if(!c[sa[i]])continue;
        rep(id,1,col){
            if(!bk[id])continue;
            ans[id][c[sa[i]]]=max(ans[id][c[sa[i]]],bk[id]);
            ans[c[sa[i]]][id]=max(ans[c[sa[i]]][id],bk[id]);
        }
        bk[c[sa[i]]]=h[i];
        rep(id,1,col)bk[id]=min(bk[id],h[i]);
    }
    rep(i,1,col){rep(j,1,col)if(i!=j)cout<<ans[i][j]<<' ';cout<<'\n';}
}
```
