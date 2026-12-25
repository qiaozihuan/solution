### P12430 \[BalticOI 2025] Exponents

先考虑转化，得到一种容易的策略。

不妨设 $b_i=\max(a_i,a_{i+1})$，那么我们一次合并的操作就变为把 $b_i$ 删掉，然后令 $b_{i-1}=\max(b_{i-1},b_i+1),b_{i-1}=\max(b_{i-1},b_i+1)$，其实就是得到一个新的 $a$ 后更新了一下前后两个 $b$ 的值。

考虑一个策略，每次删掉最小的 $b_i$ 这样显然对其他 $b_i$ 的影响是最小的，然后我们不难做到 $O(nq)$。

有了这个策略如何做呢，这个东西其实不太好做，我们不妨退一步，考虑把这个区间变为一种数，直接合并也是方便的，就是 $\lfloor\frac{cnt}{2}\rfloor$。

这个数显然选择区间的最大值。

我们发现这样就可以合并区间了，现在考虑把所有询问一起做。

由于我们不断使用最大值，笛卡尔树的性质对于这个问题来说是十分优秀的，而且还方便我们合并。

考虑建出广义笛卡尔树，然后我们在树上 $dp$。

设 $dp_i$ 为考虑第 $i$ 个结点，其中把所有结点都变为区间 $\max$ 的个数。

那么如果询问的 $l,r$ 都是笛卡尔树的区间结点的左右端点，我们就做完了。

现在考虑不是怎么做，我们不妨把询问拆开设 $ln,rn$ 表示询问区间中最左边和最右边是区间最大值的位置。

$[ln,rn]$ 的值我们快速计算，现在考虑 $[l,ln),(rn,r]$。

不妨考虑 $[l,ln)$，另外一种同理。

考虑我们建笛卡尔树的过程，我们发现如果我们考虑从 $n$ 到 $1$ 建树，那么在这个过程中的某一时刻一定使得 $[l,ln)$ 表示一段区间这个时候我们就可以在建树的过程中去动态维护 dp 值，就可以做到求得答案了。

然后是考虑如何 dp，我们不妨直接暴力，如果当前的 dp 值没有变化就退出，显然的是向上一层我们的最大值至少变化 $1$，由我们的 $\lfloor\frac{cnt}{2}\rfloor$ 可知，每次向上的次数不超过 $\log$。

更进一步的我们发现对于这个 dp 值的变化是 $O(n)$ 的，由于这个我们发现每一次向上合并一层时当前层 dp 总值都会除以 $2$ 所以应该是 $O(\sum_{i=0} \frac{n}{2^i})=O(n)$。

然后我们只需要维护建树的过程即可，即维护当前的最右链，在这个过程中计算答案。

最终时间复杂度 $O(n\log n+n+q\log n)$，带 $\log$ 的原因是我们要二分 $[l,ln),(rn,r]$ 的位置，同时还有 ST 表。

:::info[Code]
```cpp
struct node
{
	int l,r,maxx;
};
node st[N][20];
int lg[N];
int stk[N],top;
int f[N];
int a[N],b[N];
int n,m;
vector<int> ql[N],qr[N];
struct question
{
	int l,r;
}q[N];
int ans[N],cnt[N];
int pre[N];

node merge(node &x,node &y)
{
	if(x.maxx>y.maxx) return x;
	if(x.maxx<y.maxx) return y;
	return {x.l,y.r,x.maxx};
}

node query(int l,int r)
{
	int len=lg[r-l+1];
	return merge(st[l][len],st[r-(1<<len)+1][len]);
}

int push(int cnt,int x,int y)
{
//	if(x>y) cout<<"?!?!?!"<<endl,exit(0);
	if(y-x>20) return 0;
	return cnt>>(y-x);
}

void solve(vector<int> *pq)
{
	top=0;
	for(int i=1;i<=n;i++) f[i]=0;
	for(int i=1;i<n;i++)
	{
		bool fl=0;
		while(top&&b[i]>b[stk[top]]) top--,fl=1;
		int lastf=0,lastmax=0;
		if(top&&b[stk[top]]==b[i]) 
			lastmax=b[i],lastf=f[top],f[top]++; 
		else 
		{
			if(fl)
			{
				lastf=f[top+1];
				lastmax=b[stk[top+1]];
				f[top+1]=push(lastf,lastmax,b[i])+1;
			}
			else f[top+1]=1;
			stk[++top]=i;
		}
		int now=top-1;
		while(now)
		{
			int res=f[now]-push(lastf,lastmax,b[stk[now]])+push(f[now+1],b[stk[now+1]],b[stk[now]]);
			if(res==f[now]) break;
			lastf=f[now],lastmax=b[stk[now]];
			f[now]=res;
			now--;
		}
		for(auto &v:pq[i])
		{
			int l=1,r=top,pos=top+1;
			while(r>=l)
			{
				int mid=(l+r)>>1;
				if(b[stk[mid]]<ans[v]) r=mid-1,pos=mid;
				else l=mid+1;
			}
			if(pos<=top) cnt[v]=cnt[v]+push(f[pos],b[stk[pos]],ans[v]);
		}
		pre[i]=f[top];
	}
}

signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++) 
		cin>>a[i],lg[i]=__lg(i);
	for(int i=1;i<n;i++)
	{
		b[i]=max(a[i],a[i+1]);
		st[i][0]={i,i,b[i]};
		// cerr<<b[i]<<" ";
	}
	// cerr<<endl;
	for(int len=1;(1<<len)<n;len++)
		for(int i=1;i+(1<<len)-1<n;i++)
			st[i][len]=merge(st[i][len-1],st[i+(1<<(len-1))][len-1]);
	for(int i=1;i<=m;i++)
	{
		cin>>q[i].l>>q[i].r;
		q[i].r--;
		if(q[i].l>q[i].r) ans[i]=a[q[i].l];
		else 
		{
			node res=query(q[i].l,q[i].r);
			// cerr<<res.l<<" "<<res.r<<" "<<res.maxx<<endl;
			ans[i]=res.maxx;
			qr[n-q[i].l].push_back(i);
			ql[q[i].r].push_back(i);
		}
	}
	reverse(b+1,b+n);
	solve(qr);
	reverse(b+1,b+n);
	solve(ql);
	for(int i=1;i<=m;i++)
	{
		if(q[i].l>q[i].r) continue;
		node res=query(q[i].l,q[i].r);
		// cerr<<cnt[i]<<" "<<pre[res.r]-pre[res.l]+1<<" "<<res.l<<" "<<res.r<<" "<<pre[res.l]<<" "<<pre[res.r]<<endl;
		cnt[i]=cnt[i]+pre[res.r]-pre[res.l]+1;
        /*注意到这里不能写成 $pre[r]-pre[l-1]$ ，
		因为 $pre[l-1]$ 没有 $a[l]$ 做标志，
		导致这里面存储的不是可以合成 $a[l]$ 的个数。
		*/
		ans[i]=ans[i]+lg[cnt[i]]+1;
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<endl;
	return 0;
}
```
:::
