我是一个毒瘤呀，我用分块水过了这道题。

~~赛时分析复杂度分析错了，把正解扔了，写分块没写出来。~~

考虑将一个区间中能匹配的括号都匹配完后，肯定会剩下左边的若干个右括号和右边的若干个左括号。对每个块处理这样的结构，并记录两个未匹配的括号之间有多少已匹配的括号。具体见下图，其中“箭头”指向的地方可能有已经匹配的括号，注意中间还有个 $mid$。

![块](https://cdn.luogu.com.cn/upload/image_hosting/sk54wc1h.png)

修改时容易的，散块直接重构，整块打 tag。注意要维护一个块反转前和反转后的两种状态。

查询的时候，如果两个端点在一个块内，直接暴力。

考虑端点不在一个块内的情况，不妨将两边的散块当做整块处理。统计块内的最长合法串是容易的。对于跨过块的合法串，考虑维护下图的一个结构。

![栈](https://cdn.luogu.com.cn/upload/image_hosting/9yakbqvl.png)

其中，``(......(`` 表示来自同一个块内的**连续的左括号**，每个左括号的右边都有一些它所在的块内的已经匹配的括号（即第一张图中的“箭头”），注意这一段左括号可以为空。中间的”方框“表示左右两个块之间**已经匹配的括号**，以及若干个块的 $mid$。特别地，最左边的方框代表最左边的块的 $mid$。

从左到右合并整块。每加入一个新块，不断取出上面的结构的最右边的一个连续段，与新块的右括号匹配，直到新块的右括号用完或者上面的结构中的左括号用完。记 $sum$ 当前的（跨过新块的左端点的）合法串的长度（包括刚刚匹配的、块内本来就匹配的、上面结构中的”方框“）。将 $sum+ex$ 贡献到 $ans$，$ex$ 的取值分下面两种情况。

如果新块的右括号匹配完，$ex$ 为最左边的没匹配的右括号的左边的“箭头”。这时前面的合法串不可能再扩展了，这时将新块的 $mid$ 和右边连续的左括号扔到我们要维护的结构里。

如果新块的右括号用完了，如果还有没匹配的左括号，则 $ex$ 为最右边的没匹配的左括号的右边的“箭头”，否则为 $0$。这时前面的合法串还可以再扩展，将 $sum$ 和新块右边连续的左括号扔到我们要维护的结构里。

用栈维护上面的结构即可。

取块长 $B=\sqrt{N}$，总时间复杂度 $O(Q\sqrt{N})$，实际上我的块长是 $B=1500$。需要卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
void rd(){}
template<typename T,typename... U> void rd(T &x,U&... arg){
	x=0;int f=1,c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=x*10+c-48,c=getchar();
	x*=f;rd(arg...);
}
const int maxn=4e6+5,B=1500;
int N,Q,a[maxn],b[maxn],tg[maxn];
struct block{
	int mid,Max,L,R,vl[B+5],vr[B+5],sl[B+5],sr[B+5],nl,nr;
	bool tag;
	void build(int l=-1,int r=0,bool tg=0){
		if(~l) L=l,R=r,tag=tg;
		mid=Max=nl=nr=0;
		int lstl=L-1,lstr=R+1;
		for(int i=L,now=0,sum=0;i<=R;i++)
			if(a[i]^tag^1) now++;
			else if(now) now--,sum+=2;
			else lstl=i,vl[++nl]=sum,sum=0;
		for(int i=R,now=0,sum=0;i>=L;i--)
			if(a[i]^tag) now++;
			else if(now) now--,sum+=2;
			else lstr=i,vr[++nr]=sum,sum=0;
		reverse(vr+1,vr+nr+1);
		for(int i=1;i<=nl;i++) sl[i]=sl[i-1]+vl[i],Max=max(Max,vl[i]);
		for(int i=1;i<=nr;i++) sr[i]=sr[i-1]+vr[i],Max=max(Max,vr[i]);
		Max=max(Max,mid=lstr-lstl-1);
	}
}x[maxn/B+5][2];
struct info{int bi,l,r;}stk[maxn];
int mid[maxn],tp1,tp2,ans;
void ins(int i){
	ans=max(ans,x[i][tg[i]].Max);
	int sum=0,l=1,r=x[i][tg[i]].nl;
	while(l<=r&&tp1){
		info t=stk[tp1--];
		int len=min(t.r-t.l+1,r-l+1);
		sum+=2*len;
		if(len==t.r-t.l+1) sum+=mid[tp2--];
		if(!len) continue;
		sum+=x[t.bi][tg[t.bi]].sr[t.r]-x[t.bi][tg[t.bi]].sr[t.r-len];
		sum+=x[i][tg[i]].sl[l+len-1]-x[i][tg[i]].sl[l-1];
		t.r-=len,l+=len;
		if(t.r>=t.l) stk[++tp1]=t;
	}
	if(l>r){
		sum+=x[i][tg[i]].mid;
		while(tp1&&stk[tp1].l>stk[tp1].r)
			sum+=mid[tp2--],tp1--;
		int ex=0;
		if(tp1){
			info t=stk[tp1];
			ex=x[t.bi][tg[t.bi]].vr[t.r];
		}
		ans=max(ans,sum+ex);
		mid[++tp2]=sum;
	}else{
		ans=max(ans,sum+x[i][tg[i]].vl[l]);
		mid[++tp2]=x[i][tg[i]].mid;
	}
	stk[++tp1]={i,1,x[i][tg[i]].nr};
}
int main(){
	rd(N,Q);
	for(int i=1;i<=N;i++) rd(a[i]);
	for(int i=1;i<=N;i++) b[i]=(i+B-1)/B;
	for(int i=1;i<=b[N];i++)
		x[i][0].build((i-1)*B+1,min(N,i*B),0),
		x[i][1].build((i-1)*B+1,min(N,i*B),1);
	while(Q--){
		int op,l,r;rd(op,l,r);
		l=(l+ans)%N+1,r=(r+ans)%N+1;
		if(l>r) swap(l,r);
		if(op==1){
			ans=0;
			if(b[l]==b[r]){
				tp1=0;
				for(int i=l,lst=l-1;i<=r;i++)
					if(a[i]^tg[b[l]]^1) mid[++tp1]=i;
					else if(tp1){
						if(--tp1) ans=max(ans,i-mid[tp1]);
						else ans=max(ans,i-lst);
					}else lst=i;
			}else{
				int L=0,R=b[N]+1;
				tg[L]=tg[b[l]];
				x[L][tg[L]].build(l,b[l]*B,tg[b[l]]);
				tg[R]=tg[b[r]];
				x[R][tg[R]].build((b[r]-1)*B+1,r,tg[b[r]]);
				tp1=0,tp2=0;
				ins(L);
				for(int i=b[l]+1;i<b[r];i++) ins(i);
				ins(R);
			}
			printf("%d\n",ans);
		}else{
			if(b[l]==b[r]){
				for(int i=l;i<=r;i++) a[i]^=1;
				x[b[l]][0].build();
				x[b[l]][1].build();
				continue;
			}
			for(int i=l;i<=b[l]*B;i++) a[i]^=1;
			for(int i=(b[r]-1)*B+1;i<=r;i++) a[i]^=1;
			x[b[l]][0].build();
			x[b[l]][1].build();
			x[b[r]][0].build();
			x[b[r]][1].build();
			for(int i=b[l]+1;i<b[r];i++) tg[i]^=1;
		}
	}
	return 0;
}
```
