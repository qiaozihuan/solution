### 前言
主席树模板题。
### Solution
只有单点修改，我们考虑通过主席树来维护。

题目要求我们排序这 $m$ 个数组，快排或者归并排序的 $1\log$ 显然省不掉，想一下我们如何快速比对两个数组的大小。

两个数组显然有长度为非负整数的公共前缀，因此我们只需要用主席树维护区间哈希，然后二分找到两个数组间第一个不同的位置即可。

加上前面复杂度是 $2\log$ 的，可以通过。

不知道有无 $3\log$ 老哥过了。
### Code
```
const lll B=2e9+1,mod=1e17+23;
int ls[N<<5],rs[N<<5],cnt=0,rt[N],a[N];
lll val[N<<5],p[N];
int n,m;

ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
int build(int x,int l,int r){
    if(!x) x=++cnt;
    if(l==r){
        val[x]=a[l];
        return x;
    }
    int mid=(l+r)>>1;
    ls[x]=build(ls[x],l,mid);
    rs[x]=build(rs[x],mid+1,r);
    val[x]=(val[ls[x]]+val[rs[x]]*p[mid-l+1]%mod)%mod;
    return x;
}
int upd(int now,int pre,int l,int r,int u,int v){
    if(!now) now=++cnt;
    if(l==r){
        val[now]=v;
        return now;
    }
    int mid=(l+r)>>1;
    if(u<=mid) ls[now]=upd(ls[now],ls[pre],l,mid,u,v),rs[now]=rs[pre];
    else rs[now]=upd(rs[now],rs[pre],mid+1,r,u,v),ls[now]=ls[pre];
    val[now]=(val[ls[now]]+val[rs[now]]*p[mid-l+1]%mod)%mod;
    return now;
}
int com(int x,int y,int l,int r){
    if(val[x]==val[y]) return 0;
    if(l==r){
        if(val[x]<val[y]) return -1;
        else return 1;
    }
    int mid=(l+r)>>1;
    if(val[ls[x]]==val[ls[y]]) return com(rs[x],rs[y],mid+1,r);
    else return com(ls[x],ls[y],l,mid);
}
int b[N];
void sol(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    sol(l,mid);
    sol(mid+1,r);
    int p1=l,p2=mid+1,p3=l;
    while(p3<=r){
        if(p1>mid) b[p3++]=a[p2++];
        else if(p2>r) b[p3++]=a[p1++];
        else{
            int p=com(rt[a[p1]],rt[a[p2]],1,n);
            if(p==-1) b[p3++]=a[p1++];
            else if(p==1) b[p3++]=a[p2++];
            else{
                if(a[p1]<a[p2]) b[p3++]=a[p1++];
                else b[p3++]=a[p2++];
            }
        }
    }
    For(i,l,r) a[i]=b[i];
}

int main()
{
    //freopen("gcx.in","r",stdin);
    //freopen("gcx.out","w",stdout);
    n=read(),m=read();
    p[0]=1;
    For(i,1,n) p[i]=p[i-1]*B%mod;
    For(i,1,n) a[i]=read();
    rt[1]=build(rt[1],1,n);
    For(i,2,m){
        int u=read(),v=read();
        rt[i]=upd(rt[i],rt[i-1],1,n,u,v);
    }
    For(i,1,m) a[i]=i;
    sol(1,m);
    For(i,1,m) cout<<a[i]<<' ';
   	return 0;
}
```
