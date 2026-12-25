元旦！Hello 2026！

设 $S$ 中能够选出相同不相交且长度为 $w$ 子串个数最大值为 $f(w)$，答案即为 $\min_{i=1}^{K}(n-f(i)(i-1))$。

对于单个 $f(w)$ 可以直接贪心：从左往右扫并记录子串上一次被选的位置及选的个数。单次求解时间复杂度 $O(n)$，但直接哈希 + umap 会被卡常。由于只需判断相等，将 height 数组中 $<w$ 的位置断开，此时连续段内起点对应子串相等。给每段一个权值替代之前的哈希值，此时 umap 可换为数组，常数较小。

注意到 $f(w)\le\frac{n}{w}$ 且 $f(w)$ 单调，有 $O(n\sqrt n)$ 求出所有 $f(w)$ 的算法：分治，若 $f(l)=f(r)$ 则 $f(l)=f(l+1)=\dots=f(r)$，否则求解 $f(mid=\lfloor\frac{l+r}{2}\rfloor)$ 后递归处理。

证明：类似线段树结构，考虑第 $i$ 层的区间，共有 $2^i$ 个。去掉前 $2^{i/2}$ 个，易知剩余区间有 $f\le2^{i/2}$，而值相同的情况会在上一层结束。因此该层求解次数为 $O(2^{i/2})$，总求解次数为 $\sum_{i=0}^{\log_2^n}O(2^{i/2})=O(\sqrt n)$。

综上，总时间复杂度 $O(n\sqrt n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace ax_by_c{
constexpr int N=2e5+5;
struct _SA{
    int cnt[N],id[N],ork[N*2];
	void bld(int n,char *s,int *rk,int *sa,int *ht){
        int m=256;
        rep(i,1,n)rk[i]=s[i],cnt[rk[i]]++;rep(i,1,m)cnt[i]+=cnt[i-1];per(i,n,1)sa[cnt[rk[i]]--]=i;
        for(int w=1;w<=n;w<<=1){
            int idx=0;rep(i,n-w+1,n)id[++idx]=i;rep(i,1,n)if(sa[i]>w)id[++idx]=sa[i]-w;
            rep(i,1,m)cnt[i]=0;rep(i,1,n)cnt[rk[i]]++;rep(i,1,m)cnt[i]+=cnt[i-1];per(i,n,1)sa[cnt[rk[id[i]]]--]=id[i];
            rep(i,1,n)ork[i]=rk[i];int p=0;rep(i,1,n)rk[sa[i]]=(p+=(ork[sa[i]]!=ork[sa[i-1]]||ork[sa[i]+w]!=ork[sa[i-1]+w]));
            if((m=p)==n)break;
        }
        rep(i,1,n){
            ht[rk[i]]=max(ht[rk[i-1]]-1,0);
            while(s[sa[rk[i]-1]+ht[rk[i]]]==s[i+ht[rk[i]]])ht[rk[i]]++;
        }
	}
}SA;
int n,m;char s[N];
int rk[N],sa[N],ht[N],h[N],p[N],c[N];
int f[N];void cal(int w){
    h[sa[1]]=1;rep(i,2,n)h[sa[i]]=h[sa[i-1]]+(ht[i]<w);
    rep(i,1,n)p[i]=0,c[i]=0;rep(i,1,n-w+1)if(p[h[i]]<i)p[h[i]]=i+w-1,f[w]=max(f[w],++c[h[i]]);
}
void work(int l,int r){if(l>r)return ;if(f[l-1]==f[r+1])rep(i,l,r)f[i]=f[l-1];else{int mid=l+((r-l)>>1);cal(mid),work(l,mid-1),work(mid+1,r);}}
int slv(int m_,string s_){
    n=s_.size(),m=m_;rep(i,1,n)s[i]=s_[i-1];
    SA.bld(n,s,rk,sa,ht);
    cal(1),cal(n),work(2,n-1);
    int ans=n;rep(i,1,m)ans=min(ans,n-f[i]*(i-1));
    return ans;
}
void main(){
    int m_;string s_;cin>>m_>>s_;
    cout<<slv(m_,s_)<<'\n';
}
}
// int main(){
//     // freopen("A.in","r",stdin);
//     // freopen("A.out","w",stdout);
//     auto _Tst=TIME;
//     ax_by_c::main();
//     auto _Ted=TIME;
//     cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
//     return 0;
// }
int solve(int K, std::string S){return ax_by_c::slv(K,S);}
/*
ulimit -s 2097152
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
