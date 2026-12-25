首先若出现了 $>2$ 个 $x$，可以直接合成 $x+1$。考虑能凑出哪些数。

从小到大加和，若加入 $x$ 之前最高位没到 $x$ 则在此处断开，易知每个连续段能凑出其内部的和。

询问时找到首个 $a>b$ 的连续段，再在前面找到最后一个 $a<b$ 的连续段即可。

简单预处理一些信息，容易做到 $O(n+\sum m+V)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
constexpr int MB=1<<20;struct FastIO{
	char ib[MB+100],*p,*q;char ob[MB+100],*r,stk[128];int tp;FastIO(){p=q=ib,r=ob,tp=0;}~FastIO(){fwrite(ob,1,r-ob,stdout);}
	char read_char(){if(p==q){p=ib,q=ib+fread(ib,1,MB,stdin);if(p==q)return 0;}return *p++;}template<typename T>void read_int(T& x){char c=read_char(),l=0;for(x=0;!isdigit(c);c=read_char())l=c;for(;isdigit(c);c=read_char())x=x*10-'0'+c;if(l=='-')x=-x;}
    void write_char(char c){if(r-ob==MB)r=ob,fwrite(ob,1,MB,stdout);*r++=c;}template<typename T>void write_int(T x){if(x<0)write_char('-'),x=-x;do stk[++tp]=x%10+'0';while(x/=10);while(tp)write_char(stk[tp--]);}
}IO;
constexpr int N=2e6+5,mod=998244353;
int n,q,cnt[N],sum[N],hb=-1,pos[N],idx;
void add(int i){
    if(i>N-4)return ;hb=max(hb,i);
    if(++sum[i]==2)sum[i]-=2,add(i+1);
}
int col[N],cs[N],pw2[N];int gs(int l,int r){return cs[r]-(l?cs[l-1]:0);}
int m,b[N],blk,bd[N],cp[N],pr[N];
void ask(){
    IO.read_int(m);rep(i,1,m)IO.read_int(b[i]);
    bd[blk=0]=N;rep(i,1,m){
        int j=i,c=col[b[i]];while(j<m&&col[b[j+1]]==c)j++;
        int lst=pos[c+1];cp[c]=0;rep(k,i,j){
            if(gs(b[k]+1,lst-1)){cp[c]=-1;break;}
            if(!sum[b[k]]){cp[c]=1;break;}lst=b[k];
        }
        if(!cp[c]&&gs(pos[c],lst-1))cp[c]=-1;
        bd[++blk]=c,i=j;
    }
    int fir=-1;rep(i,1,blk)if(cp[bd[i]]==1){fir=i;break;}
    if(fir==-1){
        int res=0;rep(i,1,m)res=(res+pw2[b[i]])%mod;IO.write_int(res),IO.write_char('\n');
    }
    else{
        int las=-1;per(i,fir,1){
            if(cp[bd[i]]==-1){las=bd[i];break;}
            if(pr[bd[i]+1]<bd[i-1]){las=pr[bd[i]+1];break;}
        }
        if(las==-1){
            IO.write_int(-1),IO.write_char('\n');
        }
        else{
            int res=0;rep(i,1,m)if(b[i]>=pos[las])res=(res+pw2[b[i]])%mod;else break;
            res=(res+pw2[pos[las]])%mod;IO.write_int(res),IO.write_char('\n');
        }
    }
    rep(i,1,blk)cp[bd[i]]=gs(pos[bd[i]],pos[bd[i]+1]-1)?-1:0;
}
int main(){
    IO.read_int(n),IO.read_int(q);while(n--){int x;IO.read_int(x);cnt[x]++;}
    rep(i,0,N-4)while(cnt[i]>2)cnt[i]-=2,cnt[i+1]++;
    rep(i,0,N-4){if(hb<i)pos[++idx]=i;rep(_,1,cnt[i])add(i);}pos[idx+1]=N-3;
    cs[0]=sum[0],pw2[0]=1;rep(i,1,N-4)cs[i]=cs[i-1]+sum[i],pw2[i]=pw2[i-1]*2%mod;
    rep(i,1,idx){rep(j,pos[i],pos[i+1]-1)col[j]=i;cp[i]=gs(pos[i],pos[i+1]-1)?-1:0;}
    pr[idx+1]=N;per(i,idx,1)pr[i]=cp[i]==-1?i:pr[i+1];while(q--)ask();
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./% < A.in > A.out
*/
```
