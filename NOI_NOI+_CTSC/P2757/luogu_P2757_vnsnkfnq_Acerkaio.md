神奇扫描线 trick。

拿一个桶 $T_k$ 顺序标记 $T_{a_i}=1$，因为是排列，注意到如果对于存在 $j\le\min \{ a_i-1,n-a_i \}$ 满足 $T_{a_i+j}\neq T_{a_i-j}$，那么就找到了当前这个数字为中间位置的等差数列。

$T_{a_i+j}= T_{a_i-j}$ 这是一个回文串形式的式子，我们只需要线段树实现动态字符串哈希就可以 $\text{O}(\log n)$ 修改 $\text{O}(\log n)$ 查询。总时间复杂度 $\text{O}(q \log n)$。


```cpp
const int N=5e5+10,P=1331;
int f[N],a[N];
struct Segment{
    int hs,fhs;
}t[N<<2];
void push_up(rnt p,rnt l,rnt r){
    t[p].hs=t[ls].hs*f[r-mid]+t[rs].hs;
    t[p].fhs=t[rs].fhs*f[mid-l+1]+t[ls].fhs;
}
void cg(rnt p,rnt l,rnt r,rnt w){
    if(l==r)return t[p]=(Segment){1,1},void();
    if(w<=mid)cg(ls,l,mid,w);
    else cg(rs,mid+1,r,w);
    push_up(p,l,r);
}
int res1=0,res2=0,tmp=0;
void qry1(rnt p,rnt l,rnt r,rnt L,rnt R){
    if(L<=l&&r<=R)return res1+=f[tmp]*t[p].hs,tmp+=(r-l+1),void();
    if(mid<R)qry1(rs,mid+1,r,L,R);
    if(L<=mid)qry1(ls,l,mid,L,R);
}
void qry2(rnt p,rnt l,rnt r,rnt L,rnt R){
    if(L<=l&&r<=R)return res2+=f[tmp]*t[p].fhs,tmp+=(r-l+1),void();
    if(L<=mid)qry2(ls,l,mid,L,R);
    if(mid<R)qry2(rs,mid+1,r,L,R);
}
signed main(){
    f[0]=1;rep(i,1,5e5)f[i]=f[i-1]*P;
    int T;qcin>>T;
    while(T--){
        int n;qcin>>n;
        memset(t,0,sizeof(int)*(n+1)*8);
        rep(i,1,n)qcin>>a[i];
        reg bool FLAG=0;
        rep(i,1,n){
            rnt mx=min(a[i],n-a[i]+1);
            res1=res2=tmp=0;
            cg(1,1,n,a[i]);
            qry1(1,1,n,a[i]-mx+1,a[i]+mx-1);tmp=0;
            qry2(1,1,n,a[i]-mx+1,a[i]+mx-1);
            if(res1^res2){
                FLAG=1;
                break;
            }
        }
        cout<<"NY"[FLAG]<<'\n';
    }
    return 0;
}
```
