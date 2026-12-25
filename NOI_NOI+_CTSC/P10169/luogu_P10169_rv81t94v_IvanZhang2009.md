一个大概率跟别人不一样的做法。

首先观察到 $\min$ 和 $\text{mex}$ 至少有一个是 $0$。

先考虑 $\text{mex}=0$，问题变成了极差 $\le k$，且不含 $0$ 的区间个数。极差是有单调性的，随便做。

再考虑 $\min=0$，要求区间含 $0$。考虑到这个限制不好做，正难则反，用整个序列答案减去不含 $0$ 子区间答案。

我们从小到大枚举 $\max=mx$，并实时维护 $p_l=x$ 表示最小的使区间 $[l,x]$ 满足 $\text{mex}\ge mx-k$ 的 $x$。由于 $\text{mex}$ 也有单调性，我们发现 $p_l$ 是单调递增的。

考虑 $[l,p_l]$ 的限制：$\text{mex}\ge mx-k$，当 $mx$ 变大的时候，对序列的要求是在原来的基础上**必须多包含 $mx-k-1$ 这个数**。考虑枚举 $mx-k-1$ 这个数的位置，对应的就是一段区间让 $p_l$ 进行 checkmax。考虑到 $p_l$ 的单调性，实现区间推平区间 $\max$ 进行线段树二分即可。但是我们要算很多子区间的答案，不一定能一位一位枚举 $mx$。这里对 $\text{mex}$ 和 $\max$ 的值双指针即可。

再考虑区间满足 $\max=mx$。这就是平面上矩形的形式，仍然考虑线段树二分出边界，再多维护区间和即可。

时间复杂度 $\mathcal O(n\log n)$。

```cpp
int n,_,ans;
int a[500005],st[500005][24],ts[500005][24],L[500005],R[500005];
int Qst(int l,int r){
    int s=__lg(r-l+1);
    return max(ts[l][s],ts[r-(1<<s)+1][s])-min(st[l][s],st[r-(1<<s)+1][s]);
}
vector<int>occ[500005];
int mxn[2000005],seg[2000005],tag[2000005];
void build(int l,int r,int p){
    tag[p]=-1;
    if(l==r){
        seg[p]=mxn[p]=l;
        return;
    }
    int m=(l+r)>>1;
    build(l,m,p*2+1);build(m+1,r,p*2+2);
    seg[p]=seg[p*2+1]+seg[p*2+2];mxn[p]=mxn[p*2+2];
}
void pushdown(int l,int r,int m,int p){
    if(tag[p]==-1)return;
    mxn[p*2+1]=mxn[p*2+2]=tag[p*2+1]=tag[p*2+2]=tag[p];
    seg[p*2+1]=tag[p]*(m-l+1);seg[p*2+2]=(r-m)*tag[p];
    tag[p]=-1;
}
void update(int l,int r,int s,int t,int p,int val){
    if(l<=s&&t<=r){
        seg[p]=val*(t-s+1);tag[p]=val;mxn[p]=val;
        return;
    }
    int m=(s+t)>>1;
    pushdown(s,t,m,p);
    if(m>=l)update(l,r,s,m,p*2+1,val);
    if(m<r)update(l,r,m+1,t,p*2+2,val);
    seg[p]=seg[p*2+1]+seg[p*2+2];mxn[p]=mxn[p*2+2];
}
int querysum(int l,int r,int s,int t,int p){
    if(l<=s&&t<=r)return seg[p];
    int m=(s+t)>>1,res=0;
    pushdown(s,t,m,p);
    if(m>=l)res=querysum(l,r,s,m,p*2+1);
    if(m<r)res+=querysum(l,r,m+1,t,p*2+2);
    return res;
}
int query(int l,int r,int p,int val){
    if(l==r)return mxn[p]<=val? r:l-1;
    int m=(l+r)>>1;
    pushdown(l,r,m,p);
    if(mxn[p*2+1]>val)return query(l,m,p*2+1,val);
    else return query(m+1,r,p*2+2,val);
}
void solve(int l,int r,int c){
    vector<int>m;
    REP(i,l,r+1)occ[a[i]].clear(),m.pb(a[i]);
    REP(i,l,r+1)occ[a[i]].pb(i);
    build(l,r,0);
    sort(all(m));
    m.erase(unique(all(m)),m.end());
    int x=0,mex=m.size();
    REP(i,0,m.size())if(m[i]!=i){
        mex=i;
        break;
    }
    int res=0;
    for(auto i:m)if(i-_<=mex){
        while(x<(int)m.size()&&m[x]<=i-_-1){
            if(occ[m[x]][occ[m[x]].size()-1]<r)update(occ[m[x]][occ[m[x]].size()-1]+1,r,l,r,0,n);
            int lst=l;
            for(auto j:occ[m[x]]){
                int z=query(l,r,0,j);
                if(z>=lst)update(lst,z,l,r,0,j);
                lst=j+1;
            }
            ++x;
        }
        for(auto j:occ[i]){
            int ll=query(l,r,0,j-1)+1,rr=query(l,r,0,min(R[j],r));
            ll=max(ll,max(L[j],l));rr=min(rr,j);
            if(rr<max(L[j],l))continue;
            res+=(ll-max(L[j],l))*(min(R[j],r)-j+1);
            if(ll<=rr)res+=(rr-ll+1)*(min(R[j],r)+1)-querysum(ll,rr,l,r,0);
        }
    }
    ans+=c*res;
}
void Main() {//mex-1>=max-_-1
    cin>>n>>_;
    REP(i,0,n)cin>>a[i],st[i][0]=ts[i][0]=a[i];
    stack<int>s;
    L[0]=0;s.push(0);
    REP(i,1,n){
        while(s.size()&&a[s.top()]<=a[i])s.pop();
        L[i]=s.empty()? 0:s.top()+1;
        s.push(i);
    }
    while(!s.empty())s.pop();
    R[n-1]=n-1;s.push(n-1);
    for(int i=n-2;i>=0;--i){
        while(s.size()&&a[s.top()]<a[i])s.pop();
        R[i]=s.empty()? n-1:s.top()-1;
        s.push(i);
    }
    REP(j,0,__lg(n)){
        REP(i,0,n-(1<<(j+1))+1)st[i][j+1]=min(st[i][j],st[i+(1<<j)][j]),ts[i][j+1]=max(ts[i][j],ts[i+(1<<j)][j]);
    }
    solve(0,n-1,1);
    int lst=0,cur=0;
    REP(i,0,n+1)if(a[i]==0){
        if(lst==i)++lst;
        else{
            REP(j,lst,i){
                int l=j,r=i-1,res=l-1;
                while(l<=r){
                    int mid=(l+r)>>1;
                    if(Qst(j,mid)<=_)res=mid,l=mid+1;
                    else r=mid-1;
                }
                cur+=res-j+1;
            }
        }
        lst=i+1;
    }
    lst=0;
    REP(i,0,n)if(!a[i]){
        if(lst+1<=i)solve(lst,i-1,-1);
        lst=i+1;
    }
    if(lst<=n-1)solve(lst,n-1,-1);
    cout<<ans+cur<<endl;
    // ans 是 min=0 的答案，cur 是 mex=0 的答案
}
```
