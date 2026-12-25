本题的第一篇（？）树套树题解。  

## 题意  

  给出 $q$ 次询问，加入或删除一个区间 $[L,R]$。每一次询问后如果存在相交且非互相包含或覆盖的区间则输出 ``No``，否则输出 ``Yes``。  

  ## 解法  

  很容易想到转化成一个动态的二维数点问题。  

  当其他区间的的左端点在本区间左部时，若其右端点在本区间中间则冲突；当其它区间的左端点在本区间中间时，若其右端点在本区间右部则冲突。因此一个区间 $[L,R]$ 与其它区间的冲突数量，可以通过数出位于 $[(1,L),(L-1,R-1)]$ 与 $[(L+1,R+1),(R,N)]$ 两个方形区域中间的点数所确定。  

  维护一个“当前冲突数” $cnt$，当一个区间被加入时在 $cnt$ 中累积其贡献，被删除时则从 $cnt$ 中减去其贡献。当前不存在区间冲突当且仅当 $cnt=0$。  

  但是，当你信心满满地使用传统的树状数组套平衡树提交的时候，你会得到一个 ``TLE on #43``。这是**好心**的出题人为了防止使用太过一般性的方法做出该题而设下的陷阱。因此，需要想办法优化。  

  ## 优化  

  一般的树状数组中只有某些点会被频繁插入。与其在树状数组的每一个点上开一颗常数巨大的平衡树，不如在某些频繁被访问的点上开一个树状数组，剩下的点使用常数小的有序向量维护即可。  

  可以先将询问离线，对树状数组上的节点访问进行统计，再在那些被访问最频繁的节点上单开树状数组，就实现了冷热分离。  

  ## AC Code  

  ```cpp
#include<bits/stdc++.h>
using namespace std;
#define lowbit(_x) ((_x)&-(_x))

const int N=2.1e5,hot_buffer=32,rsv=32,ofs=23; //hot buffer: 预留热点树状数组数量；rsv: 有序向量空间初始预留量；ofs：防止树状数组的下标访问被特殊数据带歪而采用的随机偏移（似乎并没有什么实际作用）
int n,q,cnt,tr_id[N],m_tr[hot_buffer][N];
pair<int,int> inq[N],hot_cnt[N];
vector<int> tr[N];

void insert(int x,int y){
	for(;x<=n;x+=lowbit(x)){
		if(~tr_id[x]){
			for(int i=y;i<=n;i+=lowbit(i)) m_tr[tr_id[x]][i]++;
		}
		else tr[x].insert(lower_bound(tr[x].begin(),tr[x].end(),y),y);
	}
}

void erase(int x,int y){
	for(;x<=n;x+=lowbit(x)){
		if(~tr_id[x]){
			for(int i=y;i<=n;i+=lowbit(i)) m_tr[tr_id[x]][i]--;
		}
		else tr[x].erase(lower_bound(tr[x].begin(),tr[x].end(),y));
	}
}

int sum(int x,int y){ //count less/equal to y
	int res=0;
	for(;x;x-=lowbit(x)){
		if(~tr_id[x]){
			for(int i=y;i;i-=lowbit(i)) res+=m_tr[tr_id[x]][i];
		}
		else res+=upper_bound(tr[x].begin(),tr[x].end(),y)-tr[x].begin();
	}
	return res;
}

int range_sum(int x_1,int x_2,int y_1,int y_2){
	return sum(x_2,y_2)-sum(x_1-1,y_2)-sum(x_2,y_1-1)+sum(x_1-1,y_1-1);
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	memset(tr_id,-1,sizeof(tr_id)); //-1代表非热点
	cin>>n>>q;
	n+=ofs;
	for(int i=1,opt;i<=q;i++){
		cin>>opt;
		if(opt==1) cin>>inq[i].first;
		cin>>inq[i].second;
		if(inq[i].first){
			inq[i].first+=ofs;
			inq[i].second+=ofs;
		}
	}
	for(int i=1;i<=n;i++) hot_cnt[i].second=i;
	for(int i=1;i<=q;i++){
		if(!inq[i].first) continue;
		for(int j=inq[i].first;j<=n;j+=lowbit(j)) hot_cnt[j].first++;
	}
	sort(hot_cnt+1,hot_cnt+1+n);
	for(int i=0;i<min(hot_buffer,n);i++){
		tr_id[hot_cnt[n-i].second]=i;
	}
	for(int i=1;i<=n;i++) tr[i].reserve(rsv); //预留空间
	for(int i=1,x,y;i<=q;i++){
		if(inq[i].first){
			tie(x,y)=inq[i];
			insert(x,y);
			cnt+=range_sum(1,x-1,x,y-1)+range_sum(x+1,y,y+1,n);
		}
		else{
			x=inq[i].second;
			tie(x,y)=inq[x];
			erase(x,y);
			cnt-=range_sum(1,x-1,x,y-1)+range_sum(x+1,y,y+1,n);
		}
		if(cnt) cout<<"No\n";
		else cout<<"Yes\n";
	}
	return 0;
}
```

  ## 复杂度分析  

  设缓冲大小为 $B$，那么时间复杂度为 $O(QlogN((1-e^{-B})logN+\frac{e^{-B}log(e^{-B}N)}{w}))$，空间复杂度为 $O((B+{e^{-B}}logN)N)$。
