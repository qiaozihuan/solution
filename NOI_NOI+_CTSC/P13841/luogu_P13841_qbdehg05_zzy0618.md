注意到所有串都可以归纳为 $k$ 个 `hi` 以及一个 `he` 或 `his` 的衔接，其中 $k$ 可以为 $0$。每一个位置串长随时间都是一个分段一次函数，其中 `hi` 最为特别，需要吸收一个后面来的 `s` 才能起作用。

具体的每种串都考虑分前面是否有 `hi` 来分段，也就是前面有 `hi` 的话要看做这个位置再 `he` 状态“卡”了一下。

```
hi-he his-he her-she
hi-his hi-her his-her her-sher
hi-hi ... hi-his hi-her his-her her-sher
```

三种以上基本已经讨论全了，其中 `-` 是分隔符的意思，也就是左右个看作一个整体。

离线，记下每个部分再各个时间的状态并使用线段树维护区间的一次函数和，修改是平凡的，查询就在适当的时候线段树上二分，具体到 `l==r` 时再分讨。

怎么其他题解没有可观的代码，这里给一份。

```cpp
#include<bits/stdc++.h>
#define eb emplace_back
#define mid (l+r>>1)
#define int long long
#define mem(a) memset(a,0,sizeof(a))
using namespace std;
const int N=2e5+5;
const char C1[]={' ','h','i','s'},C2[]={' ','h','e','r'};
int k[N*4],b[N*4],op[N*4];
/*
-1 hi
-2 his
-3 he
-4 her
1~26 others
*/
char ask(int p,int l,int r,int t,int x){
    if(l==r){
        if(op[p]>=0)return 'a'+op[p]-1;
        if(op[p]==-1)return C1[x];
        if(op[p]==-2)return C1[x];
        if(op[p]==-3){x-=(t+b[p]-2);return x<=0?'s':C2[x];}
        if(op[p]==-4){x-=(t+b[p]-3);return x<=0?'s':C2[x];}
    }int lp=k[p*2]*t+b[p*2];
    if(lp>=x)return ask(p*2,l,mid,t,x);
    return ask(p*2+1,mid+1,r,t,x-lp);
}void upd(int p,int l,int r,int x,int o,int t){
    if(l==r){
        op[p]=o;
        if(o>=0){k[p]=0,b[p]=1;}
        if(o==-1){k[p]=0,b[p]=2;}
        if(o==-2){k[p]=0,b[p]=3;}
        if(o==-3){k[p]=1,b[p]=2-t;}
        if(o==-4){k[p]=1,b[p]=3-t;}
        return;
    }if(x<=mid)upd(p*2,l,mid,x,o,t);
    else upd(p*2+1,mid+1,r,x,o,t);
    k[p]=k[p*2]+k[p*2+1];
    b[p]=b[p*2]+b[p*2+1];
}
int C,T,n,m,t,A,nxt[N],tim[N];
char s[N],ans[N];
struct opt{int k,x,o;}a[N*4],q[N];
bool cmp(opt x,opt y){return x.k<y.k;}
bool ck(int x){
    if(x<1||x>=n)return 0;
    return s[x]=='h'&&s[x+1]=='i';
}void solve(){
    cin>>n>>t;
    for(int i=1;i<=n;++i)
        cin>>s[i],nxt[i]=i+1;
    for(int i=1,j,now;i<=n;++i){
        if(i+1<=n&&s[i]=='h'&&s[i+1]=='e'){
			for(nxt[i]=i+2,j=i,now=-1;ck(j-2);)
            	tim[j-=2]=(now+=2),nxt[j]=j+2;
        }if(i+2<=n&&s[i]=='h'&&s[i+1]=='i'&&s[i+2]=='s'){
            for(nxt[i]=i+3,j=i,now=0;ck(j-2);)
				tim[j-=2]=(now+=2),nxt[j]=j+2;
        }
    }
    for(int i=1;i<=n;i=nxt[i]){
        ++m;
        if(nxt[i]==i+1){
            a[++A]=(opt){0,m,s[i]-'a'+1};
        }else if(nxt[i]==i+2){
            if(s[i]=='h'&&s[i+1]=='e'){
                a[++A]=(opt){0,m,-3};
                if(ck(i-2))a[++A]=(opt){1,m,-3};
            }else{
                a[++A]=(opt){0,m,-1};
                a[++A]=(opt){tim[i],m,-2};
                a[++A]=(opt){tim[i]+1,m,-4};
                if(ck(i-2))a[++A]=(opt){tim[i]+2,m,-4};
            }
        }else{
            a[++A]=(opt){0,m,-2};
            a[++A]=(opt){1,m,-4};
            if(ck(i-2))a[++A]=(opt){2,m,-4};
        }
    }for(int i=1;i<=t;++i)
        cin>>q[i].k>>q[i].x,q[i].o=i;
    sort(q+1,q+t+1,cmp),sort(a+1,a+A+1,cmp);
    for(int i=1,j=1;i<=t;++i){
        while(j<=A&&a[j].k<=q[i].k)
            upd(1,1,m,a[j].x,a[j].o,a[j].k),++j;
        if(k[1]*q[i].k+b[1]<q[i].x)ans[q[i].o]='0';
        else ans[q[i].o]=ask(1,1,m,q[i].k,q[i].x);
    }for(int i=1;i<=t;++i)
        cout<<ans[i]<<'\n';
    mem(k),mem(b),mem(op),mem(s);
    mem(nxt),mem(tim),m=A=0;
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(cin>>C>>T;T;--T)solve();
    return 0;
}
```
