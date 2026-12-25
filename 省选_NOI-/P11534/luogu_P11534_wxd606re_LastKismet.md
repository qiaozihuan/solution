注意到每次相当于给一段区间赋值为一个等差数列状物，考虑到各点是独立的，我们不妨使用这条斜线段的纵截距统一描述整段的时间，这样一次操作就相当于一次区间覆盖，直接颜色段均摊，对答案维护一个后缀差分数组即可。

```cpp

const int N=2e5+5;

int n,m,q;

struct node{int l,r;}ns[N];
ll s[N];

map<int,ll> st;

il auto split(int x){
    auto it=--st.upper_bound(x);
    if(it->fir==x)return it;
    st[x]=it->sec;return next(it);
}

ll val[N],ans[N];int ct;

void INIT(){}
void MAIN(){
	read(n,m,q);
    rep(i,1,m)read(ns[i].l,ns[i].r);
    rep(i,1,q)read(s[i]),val[i]=s[i];
    sort(val+1,val+1+q),ct=unique(val+1,val+1+q)-val-1;
    st[1]=-INF;st[n+1]=-1;
    ll sm=1;
    rep(i,1,m){
        ll t=sm-ns[i].l+1;sm+=ns[i].r-ns[i].l+1;
        auto be=split(ns[i].l),en=split(ns[i].r+1);
        for(auto it=be;it!=en;st.erase(it++)){
            int l=it->fir,r=next(it)->fir-1;
            if(it->sec!=-INF){
                ll v=t-it->sec-1;
                int k=upper_bound(val+1,val+1+ct,v)-val-1;
                ans[k]+=r-l+1;
            }
        }st[ns[i].l]=t;
    }
    per(i,ct-1,1)ans[i]+=ans[i+1];
    rep(i,1,q)put(ans[lower_bound(val+1,val+ct+1,s[i])-val],0);
}
```
