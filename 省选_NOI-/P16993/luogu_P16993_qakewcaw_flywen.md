这玩意放 NOIP 模拟赛 T1？

算了，简单题，场切了。

简单观察一波，不妨排序。

设目前有 $x$ 个最大值 $mx$，那么每次除 $\lceil\frac{x}{2}\rceil$ 个最大值和 $p_1$，其余值都全部加 $1$。维护相对大小是等价的，相当于给 $\lceil\frac{x}{2}\rceil$ 个最大值和 $p_1$ 减 $1$。

对于最大值，$x$ 每次都会减去 $\lceil\frac{x}{2}\rceil$，我们可以 $O(\log n)$ 复杂度算出它减到 $0$ 的次数 $c$。那么 $c$ 轮后，$mx$ 会变为 $mx+c-1$。

假设次大值为 $sec$，它 $c$ 轮后会增加 $c$，与最大值的差变小 $1$。那么 $c(mx-sec)$ 轮后 $mx$ 和 $sec$ 就可以合并，从大到小扫就行。判断一下是否超过 $p_1$，如果超过 $p_1$ 就直接暴力算。

具体是怎么暴力算呢，大概就是现在有 $x$ 个最大值 $mx$，那么先以 $c-1$ 轮为单位跳到 $mx$ 即将到 $p_1$ 的时刻，然后暴力模拟 $c-1$ 轮即可。

时间复杂度 $O(n\log n)$。

::::info[赛时代码]
```cpp
#define N 100010
#define ll long long

int n;
ll ans;
ll p[N];
ll a[N];

ll sol(int cn,ll d){
	ll gt=0,tn=cn;
	while(tn){tn-=(tn+1)/2;++gt;}
	ll res=d/(gt-1)*gt;d%=(gt-1);
	for(int i=1;i<=cn;++i)a[i]=0;
	while(1){
		int mxc=0,mxp=1;
		for(int i=1;i<=cn;++i){
			if(a[i]>d)return res;
			if(a[i]>a[mxp]){mxc=0;mxp=i;}
			else if(a[i]==a[mxp])++mxc;
		}
		++res;
		mxc=(mxc+1)/2;
		for(int i=1;i<=cn;++i){
			if(a[i]==a[mxp]){
				if(mxc)--mxc;
				else ++a[i];
			}
			else ++a[i];
		}
	}
}

ll sol2(ll tar,ll px,int cx,ll py,int cy){
    ll gt=0,tn=cy;
    while(tn){tn-=(tn+1)/2;++gt;}
    ll d=tar-py;
    ll res=d/(gt-1)*gt;
    py+=d/(gt-1)*(gt-1);
    d%=(gt-1);
    tar=d+py;
    px+=res;
    for(int i=1;i<=cx;++i)a[i]=px;
    for(int i=cx+1;i<=cx+cy;++i)a[i]=py;
    while(1){
		int mxc=0,mxp=1;
		for(int i=1;i<=cx+cy;++i){
			if(a[i]>tar)return res;
			if(a[i]>a[mxp]){mxc=0;mxp=i;}
			else if(a[i]==a[mxp])++mxc;
		}
		++res;
		mxc=(mxc+1)/2;
		for(int i=1;i<=cx+cy;++i){
			if(a[i]==a[mxp]){
				if(mxc)--mxc;
				else ++a[i];
			}
			else ++a[i];
		}
	}
}

int main(){

	read(n);
	for(int i=1;i<=n;++i)read(p[i]);
	sort(p+2,p+n+1);
	ll cmx=p[n];
	for(int i=n,j=n;i>1;i=j-1){
        j=i;
		while(j-1>1&&p[j-1]==p[i])--j;
        if(i==n)continue;
        ll gt=0,tn=n-i;
        while(tn){tn-=(tn+1)/2;++gt;}
        ll cat=cmx-p[i];
        if(cmx+cat*(gt-1)>p[1]){
            printf("%lld",ans+sol2(p[1],p[i],i-j+1,cmx,n-i)-1);
            return 0;
        }
        else{
            cmx-=cat;
            p[1]-=cat*gt;
            ans+=cat*gt;
        }
    }
	printf("%lld",ans+sol(n-1,p[1]-cmx)-1);

	return 0;
}
```
::::
