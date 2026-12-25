这也太典了，不过我没见过这个套路，令人悲伤。

一个经典的 trick 是，考虑一个串 $s_1s_2\dots s_n$，考虑其一个 border $[1,k]$，那么这个 border 对应到串 $s_1s_ns_2s_{n-1}s_3s_{n-2}\dots s_ns_1$ 的一个长度为 $2k$ 的前缀回文串。

因为我们需要所有中心为 $\frac k 2$ 的子串的 border 信息，我们以 $\frac k 2$ 为中心做一个翻转即可。

然后我们需要统计的 border 在新串上面的表现形式就是，长度为偶数，从奇数位置开始的回文串。

直接使用 manacher 即可，时间复杂度 $O(nq)$。

没场切这个题，要加训串串题了 qwq。
```
const int N=1e6+5,inf=1e9+7;
int n,q,k,idx;
char s[N],t[N<<2];
int p[N<<2];
void manacher(){
	int m=idx,mxr=0,mid=0;
	for(int i=1;i<=m;i++)p[i]=0;
	p[1]=p[m]=1;
	for(int i=2;i<m;i++){
		if(i<=mxr)p[i]=min(p[mid*2-i],mxr-i+1);
		else p[i]=1;
		while(i>p[i] && t[i-p[i]]==t[i+p[i]])++p[i];
		if(i+p[i]>mxr)mxr=i+p[i]-1,mid=i;
	}
}
ll qry(int l,int r){
	//  计算 [l,r] 内部 4k+2 的数量 
	l=(l+5)/4,r=(r+2)/4;
	return r-l+1;
}
int main(){
	n=read(),q=read();
	for(int i=1;i<=n;i++)s[i]=getc();
	while(q--){
		k=read();
		int l=max(1,k-n),r=min(n,k-1); idx=0;
		t[++idx]='~';
		for(int i=l;i<=r;i++){
			t[++idx]=s[i],t[++idx]='~';
			t[++idx]=s[r+l-i],t[++idx]='~';
		}
		manacher();
		ll ans=0;
		for(int i=1;i*2-1<=idx;i++)if(t[i]=='~')
			ans+=qry(i-p[i]+1,i);
		printf("%lld\n",ans);
	}
	return 0;
}
//  Think twice,code once
```
