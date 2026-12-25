先断环成链。

考虑除非第一个取的是最小值，否则最小值都是最后取。

那么将最小值旋转到最后。问题转化为链。

接下来考虑 $[1,n-1]$ 的最小值位置 $mid$。

还有一个待求解位置 $i$。如果 $i>mid$。

那么我们会先取 $(mid,n-1]$ 的所有数。然后按照操作取 $[1,mid]$ 这一段可以用前缀和简单统计。

上面的事情启发我们，建立一棵小根笛卡尔树。

对于一个待求解位置 $i$。

他的取数路径为：取完自己的子树，然后取父亲，兄弟，取父亲的父亲，父亲的兄弟，以此类推。

而取非子树的操作是很无聊的，就只是在一个方向上一直取，可以前缀和统计。

子树内部，考虑单调栈做法，具体地。求出两边的单调栈后，是在两端的较大值取一段区间，再停下，又取一个较大值，又是一段区间。

考虑复杂度由单调栈大小决定，但是单调栈的元素全部大于子树根。

那么这些元素是左子树的极长右链和右子树的极长左链，均摊为 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace FastIO
{
	const int SIZE=(1<<21)+1;
	char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=obuf;
	char* flush(){fwrite(obuf,1,oT-oS,stdout);return oT=obuf;}
	struct Flusher{~Flusher(){flush();}}flusher;
	inline char gc(){return iS==iT && (iT=(iS=ibuf)+fread(ibuf,1,SIZE,stdin),iS==iT)?EOF:*iS++;}
	inline void pc(char c){if(oT==oS+SIZE) flush();*oT++=c;}
	template<typename T=int>
	T read(){T x=0;char ch=gc();for(;ch<'0' || ch>'9';ch=gc());for(;ch>='0' && ch<='9';ch=gc()) x=x*10+(ch-'0');return x;}
	template<typename T>
	void write(T x){if(x>=10) write(x/10);pc(x%10+'0');}
}
using FastIO::gc;
using FastIO::pc;
using FastIO::read;
using FastIO::write;
#define int long long 
struct child{
	int l,r;
}v[10000005];
int n,top,st[10000005];
long long ans[10000005];
long long sum[10000005];
int a[10000005];
long long addmk; 
long long getsum(int l,int r,bool op){
	if((l&1)^op)l++;
	//if((r&1)^op)r--;
	//r+=2;
	r+=((~r&1)^op)+1;
	//不是？std这样写有道理吗？
	return sum[l]-sum[r];
}
void dfs(int u,int l,int r){
	if(u==0)return;
	if(l>r)return;
//	cout<<u<<" "<<addmk<<"\n";
	int ls=v[u].l,rs=v[u].r;
	ans[u]+=addmk+a[u];
	for(int p=ls,q=rs,L=l,R=r;p||q;){
		if(p&&(!q||a[q]>a[p])){
			//[p+1,q-1]
			//[p+1,R]
			//
			ans[u]+=getsum(L,p,((R-p&1)^(p&1)));
			L=p+1;p=v[p].r;
		}else{
			ans[u]+=getsum(q,R,((q&1)^(q-L&1)));
			R=q-1;q=v[q].l;
		}
	}
	long long x=getsum(u,r,(u&1)^(u-l&1));
	addmk+=x;dfs(ls,l,u-1);addmk-=x;
	x=getsum(l,u,(u&1)^(r-u&1));
	addmk+=x;dfs(rs,u+1,r);addmk-=x;
}
signed main(){
	//ios::sync_with_stdio(0);
	//cin.tie(0);cout.tie(0);
	n=read();
	//cin>>n;
	int pos1=1;
	for(int i=1;i<=n;i++){
		a[i]=read();
		//cin>>a[i];
	}
	pos1=min_element(a+1,a+n+1)-a;
	rotate(a+1,a+pos1%n+1,a+n+1);
//	for(int i=1;i<=n;i++)cout<<a[i]<<" ";
//	cout<<"\n";
	for(int i=n-1;i!=0;i--)sum[i]=sum[i+2]+a[i];
//	for(int i=1;i<=n;i++){
//		sum[i][i&1]=a[i];
//		sum[i][0]+=sum[i-1][0];
//		sum[i][1]+=sum[i-1][1];
//	}
	for(int i=1;i<n;i++){
		int k=top;
		while(k&&a[st[k]]>a[i]){v[i].l=st[k];k--;}
		if(k)v[st[k]].r=i;
		//if(k<top)v[i].l=st[k+1];
		st[++k]=i;
		top=k;
	}
	if(n&1)addmk=a[n];
	int rt=st[1];
	dfs(rt,1,n-1);
	ans[n]=a[n];
	for(int i=1,j=n-1,k=0;i<=j;k^=1){
//		cout<<a[i]<<" "<<a[j]<<'\n';
		if(a[i]>a[j])ans[n]+=k*a[i++];
		else ans[n]+=k*a[j--];
	}
	
//	for(int i=1;i<=n;i++)cout<<ans[i]<<"\n";
	rotate(ans+1,ans+n-pos1+1,ans+n+1);
	for(int i=1;i<=n;i++){write(ans[i]);pc('\n');}
	pc('\n');
}

```
