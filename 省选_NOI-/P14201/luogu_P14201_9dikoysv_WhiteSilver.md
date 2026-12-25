一年前做过的题，只有 15 分，现在再做一下。

我们发现一个地方是否需要修改和它在每个区间的出现次数有关，如果是 $m$ 则不需要修改。否则需要修改。

但我们又发现一个点可以修改当且仅当它下一个出现次数小于 $m$ 的点的出现次数是 $0$。因为这样才能保证每个问题的答案相同。

然后我们发现我们可以这样做，每次找一个可以修改的点去修改，然后往前修改，直到修改到最前面也就是当前的点。直接做是 $O(n^2)$。然后我们发现这个过程中答案是不发生改变的。所以我们可以正序修改，每次往后找看一下下一个修改的点是不是没出现过，满足则修改答案，否则直接输出之前的答案即可。

现在我们只需要统计一下那些数出现过，哪些数在某些区间里没出现过即可。

统计哪些数出现过就直接差分一下看一下哪些位置被覆盖，标记一下就行。

统计哪些数在某些区间没出现过，我们发现一个大区间如果包含一个小区间，此时大区间是没必要考虑的，因为小区间的数都在大区间出现过，那大区间独有的数对结果没有影响。

去除完这些区间后我们就可以双指针维护滑动窗口，先加新区间的数，再减旧区间的数，减到 $0$ 就打标记，表示在某些区间没有出现过。

时间复杂度 $O(n \log n)$。有其他做法可以做到线性。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
//typedef long long ll;
#define int long long 
#define ls u<<1
#define rs u<<1|1
#define pb push_back
#define vi vector<int> 
#define pr pair<int,int>
#define mp make_pair
#define lowbit(x) x&(-x)
#define Shirakami Fubuki
#ifdef ONLINE_JUDGE
static char buf[4500000],*p1=buf,*p2=buf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,4500000,stdin),p1==p2)?EOF:*p1++
#endif
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    if(ch=='-') f=-1;
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+ch-'0',ch=getchar();
    return x*f;
}
const int ri=2e6+5;

int n,m,a[ri],s[ri],pre[ri],tot;
bool vis[ri],v[ri],bl[ri];
int in[ri];

struct node{
	int l,r;
}q[ri],nw[ri];

bool cmp(node a,node b){
	if(a.l!=b.l) return a.l<b.l;
	return a.r<b.r;
}

signed main(){
    scanf("%d%d",&n,&m);
    for(int i=1;i<=n;i++){
	    scanf("%d",&a[i]);
	}
	for(int i=1;i<=m;i++){
	    scanf("%d%d",&q[i].l,&q[i].r);
	}
	sort(q+1,q+m+1,cmp);
	nw[++tot]=q[1];
	for(int i=2;i<=m;i++){
		while(q[i].l==nw[tot].l&&i<=m) i++;
		if(i>m) break;
//		cout<<q[i].l<<" "<<q[i].r<<endl;
		while(q[i].r<=nw[tot].r) tot--;
		nw[++tot]=q[i];
	}
	for(int i=1;i<=m;i++){
		s[q[i].l]++;
		s[q[i].r+1]--;
//		cout<<nw[i].l<<" "<<nw[i].r<<endl; 
	}
	for(int i=1;i<=n;i++){
	    pre[i]=pre[i-1]+s[i];
//	    cout<<"pre["<<i<<"]: "<<pre[i]<<endl; 
	    if(pre[i]) vis[a[i]]=1;
	}
	int h=1,t=1;
	for(int i=0;i<=2*n;i++) in[i]=1;
    while(t<=nw[1].r){
		in[a[t]]++;
		t++;
    }
    while(h<nw[1].l){
    	in[a[h]]--;
    	h++;
	}
	for(int i=0;i<=2*n;i++){
		in[i]--;
		if(!in[i]) v[i]=1; 
	}
	for(int i=2;i<=tot;i++){
		while(t<=nw[i].r){
			in[a[t]]++;
			t++;
	    }
	    while(h<nw[i].l){
	    	in[a[h]]--;
	    	if(in[a[h]]==0) v[a[h]]=1;
	    	h++;
		}
	}
//	cout<<v[5]<<" "<<vis[5]<<endl;
	for(int i=0,num=0,ans=-1;i<=n;i++){
		if(i==0){
			while(!v[num]&&vis[num]) num++;
			if(vis[num]) puts("-1");
			else printf("%lld\n",num),ans=num;
			vis[num]=1,v[num]=0;
			continue;
		} 
		while(!v[num]&&vis[num]) num++;
		if(!vis[num]) printf("%lld\n",num),ans=num;
		else printf("%lld\n",ans);
	    vis[num]=1,v[num]=0;
	}
	return 0;
}
```

::::

::::info[85pts 的一组 hack 数据]
```
输入:
19 8
11 16 8 14 6 13 10 9 12 18 6 17 12 1 16 14 17 2 5
2 13
2 18
5 19
8 9
5 14
9 19
8 13
4 14
输出:
0
0
0
3
4
4
4
7
7
7
7
11
11
11
15
15
15
15
19
20 
```

::::
