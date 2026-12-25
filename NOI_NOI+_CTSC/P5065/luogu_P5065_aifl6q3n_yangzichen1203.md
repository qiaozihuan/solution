分块好题。

发现这个询问用线段树很不好维护，所以考虑分块。以下设块长为 $O(B)$ ，分成 $O(\frac{n}{B})$ 块。

考虑如何处理询问。我们把贡献分成块内和块间两部分。**对于块内贡献**，因为 or 和很大，而块长很小，所以我们考虑记录每一个长度所对应的最大 or 和，每次询问二分答案，时间复杂度 $O(\frac{n}{B}\log B)$。**对于块间贡献**，考虑递推求解，扫到当前块时，用之前块的后缀 or 和和当前块的前缀 or 和做双指针，然后把当前块的后缀 or 和加入维护的 or 和。由于前后缀 or 和只有 $O(\log V)$ 种，所以时间复杂度 $O(\frac{n}{B}\log V)$。

考虑如何处理修改，因为是单点修改，所以直接块内重构即可。前后缀 or 和是好求的，时间复杂度 $O(B)$；考虑如何快速求出每一个长度所对应的最大 or 和，我们发现这件事和全局询问很像，所以同样维护扫到一个数前的前缀 or 和，然后把这个数加入，时间复杂度 $O(B\log V)$。

设 $m_1$ 为修改操作，$m_2$ 为询问操作，总时间复杂度为 $O((\frac{n}{B}+m_1)B\log V+m_2\frac{n}{B}\log V)$。当 $B=\sqrt{\frac{nm_2}{m_1}}$ 时，取到最优时间复杂度 $O(n\log V+\sqrt{nm_1m_2}\log V)$。

卡常建议：

1.把所有 vector 换成静态数组，会快 $1$ 倍。

2.想办法避免排序带来的 $O(\log\log V)$，或者尝试离线下来计算 $m_1,m_2$，后调整块长，避免被全是修改的数据卡掉（最后一个点有 $99\%$ 的操作为操作 $1$）。

最大点 $\texttt{620\ ms,1.30\ MB}$，感觉挺快的。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 50005
#define MAXSZ 230
#define MAXBS 230
#define MAXV 31
int n,m,a[MAXN];
int sz,bs,L[MAXBS],R[MAXBS],id[MAXN];
pair<int,int> pre[MAXBS][MAXV],suf[MAXBS][MAXV];
int presz[MAXBS],sufsz[MAXBS];
int f[MAXBS][MAXSZ];
bool cmp(int x,int y){
	return x>y;
}
void build(int c){
	presz[c]=0;
	sufsz[c]=0;
	memset(f[c],0,sizeof(f[c]));
	int now=0;
	For(i,L[c],R[c]){
		if((now|a[i])!=now){
			now|=a[i];
			pre[c][presz[c]++]={now,i-L[c]+1};
		}
	}
	now=0;
	dFor(i,R[c],L[c]){
		if((now|a[i])!=now){
			now|=a[i];
			suf[c][sufsz[c]++]={now,R[c]-i+1};
		}
	}
	pair<int,int> v[MAXV]={};
	int vsz=0;
	For(i,L[c],R[c]){
		f[c][1]=max(f[c][1],a[i]);
		For(j,0,vsz-1){
			f[c][v[j].second+1]=max(f[c][v[j].second+1],v[j].first|a[i]);
		}
		pair<int,int> p[MAXV+1]={{a[i],1}};
		int psz=1;
		For(j,0,vsz-1){
			p[psz++]={v[j].first|a[i],v[j].second+1};
		}
		vsz=0;
		int last=-1;
		For(j,0,psz-1){
			if(p[j].first!=last){
				v[vsz++]=p[j];
				last=p[j].first;
			}
		}
	}
	For(i,2,R[c]-L[c]+1){
		f[c][i]=max(f[c][i],f[c][i-1]);
	}
}
void init(){
	sz=sqrt(n);bs=(n+sz-1)/sz;
	For(i,1,bs){
		L[i]=R[i-1]+1;
		R[i]=min(n,i*sz);
	}
	For(i,1,bs){
		For(j,L[i],R[i]){
			id[j]=i;
		}
		build(i);
	}
}
int query(int k){
	int ans=n+1;
	pair<int,int> v[MAXV]={};
	int vsz=0;
	For(i,1,bs){
		int pos=lower_bound(f[i]+1,f[i]+R[i]-L[i]+2,k)-f[i];
		if(pos!=R[i]-L[i]+2){
			ans=min(ans,pos);
		}
		int now=vsz-1;
		For(j,0,presz[i]-1){
			int x=pre[i][j].first,pos=pre[i][j].second;
			while(now>=0&&(v[now].first|x)>=k){
				now--;
			}
			if(now!=vsz-1){
				ans=min(ans,pos+v[now+1].second);
			}
			if(now==-1) break;
		}
		pair<int,int> p[MAXV*2];
		int psz=0;
		int t=suf[i][sufsz[i]-1].first;
		For(j,0,sufsz[i]-1){
			p[psz++]=suf[i][j];
		}
		For(j,0,vsz-1){
			p[psz++]={v[j].first|t,v[j].second+R[i]-L[i]+1};
		}
		vsz=0;
		int last=-1;
		For(j,0,psz-1){
			if(p[j].first!=last){
				v[vsz++]=p[j];
				last=p[j].first;
			}
		}
	}
	if(ans==n+1) return -1;
	else return ans;
}
int main(){
	freopen("P5065.in","r",stdin);
	freopen("TLE.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	For(i,1,n){
		cin>>a[i];
	}
	init();
	while(m--){
		int op;
		cin>>op;
		if(op==1){
			int x,k;
			cin>>x>>k;
			a[x]=k;
			build(id[x]);
		}else{
			int k;
			cin>>k;
			cout<<query(k)<<'\n';
		}
	}
	return 0;
}
```
:::
