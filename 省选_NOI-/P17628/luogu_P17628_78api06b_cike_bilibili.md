假设读者已经会了 B1 的那个做法，考虑更加精细的分析，我们考虑把相同的值缩成一段，那么可以证明，经过 $c$ 次操作过后序列的段数是 $O(c)$ 级别的。

考虑对每个序列操作的次数 $c_i$ 根号分治：

+ $c_i>\sqrt m$，用 B1 的方法做就好了。
+ $c_i \le \sqrt m$，则连续段段数是 $O(\sqrt m)$ 级别，我们直接按段来维护，每一次类似于归并一样合并起来即可。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    }
    const int N=500005;
    int n,Q;
    struct node{
        int t,p,l,id;
        bool operator<(const node &a)const{
            if(t==a.t)return id<a.id;
            return t<a.t;
        }
    }q[N];
    struct DS{
        int a[N],b[N];
        int L,R;
        void clear(){
            for(int i=L;i<=R;i++)a[i]=b[i]=0;
            L=R=1;
            a[1]=1,b[1]=n;
        }
        void work_pre(int l){
            vector<pair<int,int> >pre,suf;//sum,len
            int now=l;
            int pos=0;
            while(now){
                if(now>b[L])pre.push_back({a[L],b[L]}),now-=b[L],a[L]=b[L]=0,++L;
                else pre.push_back({a[L],now}),b[L]-=now,now=0;
                if(!b[L])a[L++]=0;
            }
            for(int i=R;i>=L;i--)suf.push_back({a[i],b[i]}),a[i]=b[i]=0;
            L=1,R=0;
            while(pre.size()&&suf.size()){
                pair<int,int> &p=pre.back(),&s=suf.back();
                ++R;
                if(p.second==s.second)a[R]=p.first+s.first,b[R]=p.second,pre.pop_back(),suf.pop_back();
                else if(p.second<s.second)a[R]=p.first+s.first,b[R]=p.second,s.second-=p.second,pre.pop_back();
                else a[R]=p.first+s.first,b[R]=s.second,p.second-=s.second,suf.pop_back();
            }
            while(pre.size()){
                ++R;
                a[R]=pre.back().first,b[R]=pre.back().second;
                pre.pop_back();
            }
            while(suf.size()){
                ++R;
                a[R]=suf.back().first,b[R]=suf.back().second;
                suf.pop_back();
            }
        }
        void work_suf(int l){
            vector<pair<int,int> >pre,suf;//sum,len
            int now=l;
            int pos=0;
            while(now){
                if(now>b[R])suf.push_back({a[R],b[R]}),now-=b[R],a[R]=b[R]=0,--R;
                else suf.push_back({a[R],now}),b[R]-=now,now=0;
                if(!b[R])a[R--]=0;
            }
            for(int i=L;i<=R;i++)pre.push_back({a[i],b[i]}),a[i]=b[i]=0;
            L=n,R=n-1;
            while(pre.size()&&suf.size()){
                pair<int,int> &p=pre.back(),&s=suf.back();
                --L;
                if(p.second==s.second)a[L]=p.first+s.first,b[L]=p.second,pre.pop_back(),suf.pop_back();
                else if(p.second<s.second)a[L]=p.first+s.first,b[L]=p.second,s.second-=p.second,pre.pop_back();
                else a[L]=p.first+s.first,b[L]=s.second,p.second-=s.second,suf.pop_back();
            }
            while(pre.size()){
                --L;
                a[L]=pre.back().first,b[L]=pre.back().second;
                pre.pop_back();
            }
            while(suf.size()){
                --L;
                a[L]=suf.back().first,b[L]=suf.back().second;
                suf.pop_back();
            }
        }
        int ask(){
            int ans=0;
            for(int i=L;i<=R;i++)if(b[i])ans=max(ans,a[i]);
            return ans;
        }
    }T;
    int a[N];
    int res[N];
    signed main(){
        n=read(),Q=read();
        for(int i=1;i<=Q;i++)q[i].t=read(),q[i].p=read(),q[i].l=read(),q[i].id=i;
        sort(q+1,q+1+Q);
        int qL=1;
        while(qL<=Q){
            int qR=qL;
            while(qR<Q&&q[qR+1].t==q[qR].t)++qR;
            if(qR-qL+1>=400){
                for(int i=1;i<=n;i++)a[i]=1;
                int L=1,R=n;
                bool opt=0;
                int ans=1;
                for(int i=qL;i<=qR;i++){
                    int p=q[i].p-1,l=q[i].l;
                    if(p)l=(R-L+1)-l;
                    p^=opt;
                    if(p==0){//放到右边
                        if(2*l<=R-L+1){
                            for(int j=L;j<=L+l-1;j++)a[L+l+(L+l-1-j)]+=a[j],ans=max(ans,a[L+l+(L+l-1-j)]),a[j]=0;
                            L+=l;
                        }else{
                            l=(R-L+1)-l;
                            opt^=1;
                            for(int j=R;j>=R-l+1;j--)a[R-l-(j-(R-l+1))]+=a[j],ans=max(ans,a[R-l-(j-(R-l+1))]),a[j]=0;
                            R-=l;
                        }
                    }else{
                        if(2*l<=R-L+1){
                            for(int j=R;j>=R-l+1;j--)a[R-l-(j-(R-l+1))]+=a[j],ans=max(ans,a[R-l-(j-(R-l+1))]),a[j]=0;
                            R-=l;
                        }else{
                            l=(R-L+1)-l;
                            opt^=1;
                            for(int j=L;j<=L+l-1;j++)a[L+l+(L+l-1-j)]+=a[j],ans=max(ans,a[L+l+(L+l-1-j)]),a[j]=0;
                            L+=l;
                        }
                    }
                    res[q[i].id]=ans;
                }
            }else{
                T.clear();
                int len=n;
                for(int i=qL;i<=qR;i++){
                    int p=q[i].p-1,l=q[i].l;
                    if(!p)T.work_pre(l);
                    else T.work_suf(len-l);
                    len=max(len-l,l);
                    res[q[i].id]=T.ask();
                }
            }
            qL=qR+1;
        }
        for(int i=1;i<=Q;i++)cout<<res[i]<<'\n';
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
