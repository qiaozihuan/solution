神了一道给我写破防的题目。卡常后还超时，问 AI 竟然是少写一个括号引起的。
### 思路
显然想要把区间合并，先预处理出来有多少不同的黑白连续区间。  
然后考虑合并，合并的代价即为区间长度。贪心的想，每次选用花费最少的区间使其翻转颜色，这样中间和左右合并为一个区间。可是可能存在只将左右翻转花费更少，所以考虑反悔贪心，用堆维护即将合并翻转的值。    
我的代码在考虑合并时用一个并查集维护了一下，最后合并后左右指向中间，这样只用考虑中间变换，不用管左右的变化。  
然后分两种情况，边界和中间。  
边界合并，会减少一个区间，两个变一个。  
中间合并，会减少两个区间，三个变一个。  
所以边界直接单独判断，分四种情况，左端点翻转 / 不翻转，右端点翻转 / 不翻转。  
### 细节
1. 要处理好每个点前驱后继。
2. 由于边界已经单独考虑，所以在后面再遇到边界的话直接跳。
3. 判断好堆是否为空。~~被硬控了 114514 秒~~。
4. 反悔的时候要考虑好新的节点长度，是左右长度减中间长度，这样才能让原先累加的中间贡献在后面被减去。
::::info[code]
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define pai pair<int,int>
using namespace std;
int a[200005],pre[200005],nxt[200005],b[200005];
bool cur[200005],be[200005];int fat[200005],num;
int find(int x){return fat[x]==x?x:fat[x]=find(fat[x]);}
struct aa
{
	int len,id;
};
struct cmp
{
	bool operator()(const aa&a,const aa& b)
	{
		return a.len>b.len;
	}
};
struct bb
{
	int len;
	bool cur;
}Begin[200005],End[200005];
int ans=INT_MAX,cnt;
int n,k;
void solve1()
{
	priority_queue<aa,vector<aa>,cmp> q;
	for(int i=1;i<=cnt;i++)
	{
		pre[i]=i-1;nxt[i]=i+1;cur[i]=Begin[i].cur;
		a[i]=Begin[i].len;be[i]=0;fat[i]=i;
	}
	nxt[cnt]=0;pre[0]=0,nxt[0]=0;
	for(int i=1;i<=cnt;i++)
	{
		 q.push((aa){a[i],i});
	}
	int num=cnt,sum=0;
	bool did=0;
	if(cnt<=k) did=1;
	while(cnt>k&&q.size()>1)
	{
		while(!q.empty()&&(be[q.top().id]||!pre[q.top().id]||!nxt[q.top().id])) q.pop();
		if(q.empty()) break;
		sum+=q.top().len;
		int u=q.top().id;
		cnt-=2;
		if(cnt<=k) did=1;
		q.pop();
		int l=pre[u],r=nxt[u];
		a[u]=a[l]+a[r]-a[u];cur[u]^=1;
		nxt[u]=nxt[r];pre[u]=pre[l];
		if(l)
		{
			int h=find(l);
			fat[h]=u;be[l]=1;
			if(pre[l]) nxt[pre[l]]=u;
		}
		if(r)
		{
			int h=find(r);
			fat[h]=u;be[r]=1;
			if(nxt[r]) pre[nxt[r]]=u;
		}
		q.push((aa){a[u],u});
	}
	if(did&&ans>sum)
	{
		ans=sum;
		for(int i=1;i<=num;i++)
		{
			int h=find(i);
			End[i]={Begin[i].len,cur[h]};
		}
	}
}
void solve2()
{
	priority_queue<aa,vector<aa>,cmp> q;
	for(int i=1;i<=cnt;i++)
	{
		pre[i]=i-1;nxt[i]=i+1;cur[i]=Begin[i].cur;
		a[i]=Begin[i].len;be[i]=0;fat[i]=i;
	}
	nxt[cnt]=0;pre[0]=0,nxt[0]=0;
	pre[2]=0;a[2]+=a[1];fat[1]=2;
	for(int i=2;i<=cnt;i++)
	{
		 q.push((aa){a[i],i});
	}
	int sum=a[1];bool did=0;cnt--;
	if(cnt<=k) did=1;
	while(cnt>k&&q.size()>1)
	{
		while(!q.empty()&&(be[q.top().id]||!pre[q.top().id]||!nxt[q.top().id])) q.pop();
		if(q.empty()) break;
		sum+=q.top().len;
		int u=q.top().id;
		cnt-=2;
		if(cnt<=k) did=1;
		q.pop();
		int l=pre[u],r=nxt[u];
		a[u]=a[l]+a[r]-a[u];cur[u]^=1;
		nxt[u]=nxt[r];pre[u]=pre[l];
		if(l)
		{
			int h=find(l);
			fat[h]=u;be[l]=1;
			if(pre[l]) nxt[pre[l]]=u;
		}
		if(r)
		{
			int h=find(r);
			fat[h]=u;be[r]=1;
			if(nxt[r]) pre[nxt[r]]=u;
		}
		q.push((aa){a[u],u});
	}
	if(did&&ans>sum)
	{
		ans=sum;
		for(int i=1;i<=num;i++)
		{
			int h=find(i);
			End[i]={Begin[i].len,cur[h]};
		}
	}
}
void solve3()
{
	priority_queue<aa,vector<aa>,cmp> q;
	for(int i=1;i<=cnt;i++)
	{
		pre[i]=i-1;nxt[i]=i+1;cur[i]=Begin[i].cur;
		a[i]=Begin[i].len;be[i]=0;fat[i]=i;
	}
	nxt[cnt]=0;pre[0]=0,nxt[0]=0;
	nxt[cnt-1]=0;a[cnt-1]+=a[cnt];fat[cnt]=cnt-1;
	for(int i=1;i<cnt;i++)
	{
		 q.push((aa){a[i],i});
	}
	int sum=a[cnt];bool did=0;
	cnt--;
	if(cnt<=k) did=1;
	while(cnt>k&&q.size()>1)
	{
		while(!q.empty()&&(be[q.top().id]||!pre[q.top().id]||!nxt[q.top().id])) q.pop();
		if(q.empty()) break;
		sum+=q.top().len;
		int u=q.top().id;
		cnt-=2;
		if(cnt<=k) did=1;
		q.pop();
		int l=pre[u],r=nxt[u];
		a[u]=a[l]+a[r]-a[u];cur[u]^=1;
		nxt[u]=nxt[r];pre[u]=pre[l];
		if(l)
		{
			int h=find(l);
			fat[h]=u;be[l]=1;
			if(pre[l]) nxt[pre[l]]=u;
		}
		if(r)
		{
			int h=find(r);
			fat[h]=u;be[r]=1;
			if(nxt[r]) pre[nxt[r]]=u;
		}
		q.push((aa){a[u],u});
	}
	if(did&&ans>sum)
	{
		ans=sum;
		for(int i=1;i<=num;i++)
		{
			int h=find(i);
			End[i]={Begin[i].len,cur[h]};
		}
	}
}
void solve4()
{
	priority_queue<aa,vector<aa>,cmp> q;
	for(int i=1;i<=cnt;i++)
	{
		pre[i]=i-1;nxt[i]=i+1;cur[i]=Begin[i].cur;
		a[i]=Begin[i].len;be[i]=0;fat[i]=i;
	}
	nxt[cnt]=0;pre[0]=0,nxt[0]=0;
	pre[2]=0;a[2]+=a[1];
	nxt[cnt-1]=0;a[cnt-1]+=a[cnt];
	fat[1]=2;fat[cnt]=cnt-1;
	for(int i=2;i<cnt;i++)
	{
		 q.push((aa){a[i],i});
	}
	int sum=a[cnt]+a[1];bool did=0;
	cnt-=2;
	if(cnt<=k) did=1;
	while(cnt>k&&q.size()>1)
	{
		while(!q.empty()&&(be[q.top().id]||!pre[q.top().id]||!nxt[q.top().id])) q.pop();
		if(q.empty()) break;
		sum+=q.top().len;
		int u=q.top().id;
		cnt-=2;
		if(cnt<=k) did=1;
		q.pop();
		int l=pre[u],r=nxt[u];
		a[u]=a[l]+a[r]-a[u];cur[u]^=1;
		nxt[u]=nxt[r];pre[u]=pre[l];
		if(l)
		{
			int h=find(l);
			fat[h]=u;be[l]=1;
			if(pre[l]) nxt[pre[l]]=u;
		}
		if(r)
		{
			int h=find(r);
			fat[h]=u;be[r]=1;
			if(nxt[r]) pre[nxt[r]]=u;
		}
		q.push((aa){a[u],u});
	}
	if(did&&ans>sum)
	{
		ans=sum;
		for(int i=1;i<=num;i++)
		{
			int h=find(i);
			End[i]={Begin[i].len,cur[h]};
		}
	}
}
int read()
{
	int x=0;char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c<='9'&&c>='0') 
	{
		x=(x<<3)+(x<<1)+(c^'0');
		c=getchar();
	}
	return x;
}
signed main()
{
	int t;t=read();
	while(t--)
	{
		n=read();k=read();
		ans=INT_MAX;
		cnt=0;int len=0;bool now=0;
		for(int i=1;i<=n;i++)
		{
			char c;cin>>c;
			if(c=='0'){
				if(now){
					Begin[++cnt]={len,1};
					len=0;now=0;
				}
				len++;
			}
			else{
				if(!now){
					if(i!=1){
						Begin[++cnt]={len,0};
						len=0;
					}
					now=1;
				}
				len++;
			}
		}
		Begin[++cnt]={len,now};
		num=cnt;solve1();
		cnt=num;solve2();
		cnt=num;solve3();
		cnt=num;solve4();
		for(int i=1;i<=num;i++)
		{
			for(int j=1;j<=End[i].len;j++)
			{
				putchar(End[i].cur+'0');
			}
		}
		putchar('\n');
	}
}
```

::::
