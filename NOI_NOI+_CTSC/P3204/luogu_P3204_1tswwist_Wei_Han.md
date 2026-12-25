双倍经验 [CF917C](https://www.luogu.com.cn/problem/CF917C)。

每次只能让最左边的一辆车走，那么所有车在任意时刻会形成一个长 $P$ 的区间，而 $P$ 很小，我们考虑直接状压所有车的位置，压成二进制位相互转移，这里比较好写，判定两个数异或起来是不是只有不超过一位不同就好了，转移系数都是 $1$。

$n$ 很大，这东西还是线性 dp，因此考虑矩阵快速幂优化，我们只需要 $\operatorname{popcount}(i)=k$ 的，因此矩阵大小在 $150$ 左右。

取 $w=152$，时间复杂度 $O(w^3\log n)$。

```cpp
const ll N=1e6+5,M=2e4+5;
ll x,n,q,k,id[N],w[N],cnt;
vector<pii> Q;
struct Mat
{
    ll a[150][150],n,m;
    Mat(ll _n,ll _m){n=_n,m=_m;fo(1,i,n) fo(1,j,m) a[i][j]=0;}
    Mat operator *(const Mat &b){Mat ans(n,b.m);fo(1,i,n) fo(1,j,b.m) fo(1,k,m) (ans.a[i][j]+=a[i][k]*b.a[k][j]%mod)%=mod;return ans;}
};
signed main(){
    read(n,x,k);
    fo((1<<k-1),i,(1<<k)-1) if(bct(i)==x) id[++cnt]=i,w[i]=cnt;Mat beg(cnt,cnt);
    fo(1,i,cnt) fo(1,j,cnt) if(bct(((id[i]^(1<<k-1))<<1)^id[j])<=1) beg.a[i][j]=1;
    ll pre=x,msk=0,len=n-pre;Mat cur(cnt,1);fo(0,i,x-1) msk|=1<<i;cur.a[w[msk]][1]=1;
    Mat opt(cnt,cnt);fo(1,i,cnt) opt.a[i][i]=1;
    while(len)
    {
        if(len&1) opt=opt*beg;
        beg=beg*beg;len>>=1;
    }
    wr(opt.a[cnt][cnt]),pr;
    return 0;
}
```
