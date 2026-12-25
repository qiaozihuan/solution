# 题目链接

首先考虑莫队。

发现这东西显然可以开两个桶来维护。

具体的，设 $b_i$ 表示这个区间有几个数字值为 $i$，$c_i$ 表示 $b$ 序列有几个数字值为 $i$。

那么答案即为 $\max_{i=1}^{n} (c_i \times i)$。

考虑咋维护这个东西。

注意到 $\displaystyle\sum_{i=1}^{n} [i \ge B][c_i > 0]$ 的值 $\le B$，于是我们开一个 vector 维护 $i \ge B$ 且 $c_i > 0$ 的所有 $i$ 即可。

$B$ 取 $450$ 即可通过。

# 参考代码

```cpp
ll n,m;
ll L,R;
ll ans[1000010];
ll B[1000010];
ll a[1000010];
ll b[1000010];
ll c[1000010];
ll d[1000010];
ll l[1000010],r[1000010];
ll pos[1000010];
ll ss;
ll sq;
struct node{
    ll l,r,id;
}q[1000010];
bool cmp(node x,node y)
{
    if((x.l-1)/sq!=(y.l-1)/sq)
        return x.l<y.l;
    if(((x.l-1)/sq)&1)
        return x.r<y.r;
    return x.r>y.r;
}
vector<ll>v;
ll vis[1000010];
ll sz;
void clear()
{
	sz=0;
    v.clear();
    forl(i,0,n+2)
        vis[i]=0,
		pos[i]=-1;
    forl(i,1,n)
        if(i<=sq || d[i]>0)
            vis[i]=1,
            v.pb(i),
			pos[i]=sz++;
}
void Add(ll x)
{
    ss++;
    // if(ss%n==0)
    //     clear();
    ll num=b[a[x]];
    c[num]--;
    d[num]=c[num]*num;

    b[a[x]]++;
    if(!vis[b[a[x]]])
    {
    	if(pos[num]!=-1 && !c[num])
    	{
    		v[pos[num]]=b[a[x]];
    		pos[num+1]=pos[num];
    		pos[num]=-1;
    		
    		vis[num+1]=1,
    		vis[num]=0;
		}
    	else
		    vis[num+1]=1,
		    pos[num+1]=sz++,
    	    v.pb(num+1);
	}
    c[num+1]++;
    d[num+1]=c[num+1]*(num+1);
}
void Del(ll x)
{
    ss++;
    // if(ss%n==0)
    //     clear();
    c[b[a[x]]]--;
    d[b[a[x]]]=c[b[a[x]]]*b[a[x]];

    b[a[x]]--;
    if(!vis[b[a[x]]])
    {
    	if(pos[b[a[x]]+1]!=-1 && !c[b[a[x]]+1])
    	{
    		v[pos[b[a[x]]+1]]=b[a[x]];
    		pos[b[a[x]]]=pos[b[a[x]]+1];
    		pos[b[a[x]]+1]=-1;
    		
    		vis[b[a[x]]+1]=0,
    		vis[b[a[x]]]=1;
		}
    	else
		    vis[b[a[x]]]=1,
		    pos[b[a[x]]]=sz++,
    	    v.pb(b[a[x]]);
	}
        
    c[b[a[x]]]++;
    d[b[a[x]]]=c[b[a[x]]]*b[a[x]];
}
/*
注意到 x>sq 时，

d[x]>0 的 x 个数只有 sq 个，维护 d[x]>0 的 pos。

每 n 次操作重构一次。

对完了。
*/
ll Query()
{
    ll A=0;
    for(auto i:v)
        Max(A,d[i]);
    return A;
}
void _clear(){}
void solve()
{
    _clear();
    sq=450;
    cin>>n>>m;
    forl(i,1,n)
    {
        l[i]=r[i-1]+1;
        r[i]=min(sq,n);
        forl(j,l[i],r[i])
            B[j]=i;
    }
    forl(i,1,n)
        cin>>a[i];
    forl(i,1,m)
        cin>>q[i].l>>q[i].r,
        q[i].id=i;
    sort(q+1,q+1+m,cmp);
    L=1,R=0;
    forl(i,1,m)
    {
        while(L>q[i].l)
            Add(--L);
        while(R<q[i].r)
            Add(++R);
        while(L<q[i].l)
            Del(L++);
        while(R>q[i].r)
            Del(R--);
        ans[q[i].id]=Query();
    }
    forl(i,1,m)
        cout<<ans[i]<<endl;
}
```
