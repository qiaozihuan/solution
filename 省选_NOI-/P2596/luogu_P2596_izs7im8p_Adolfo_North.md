::::info[AI 提示]
文章采用 DeepSeek-V4.1-Flash 润色。
::::

::::info[亡语·一]
大抵是 OI 生涯最后一篇题解了，写一个老的省选题，算是弥补没有站上省选赛场的遗憾吧。
::::
大家都使用了平衡树，这里给一个树状数组的做法。
我们先记下每本书的位置，和每个位置对应的书，并且在树状数组上给对应的位置打上 $1$。

操作一和二很简单，只要在当前的队首，队尾开新的下标，再在树状数组上做标记即可。

操作四直接对当前位置前面的下标在树状数组上求和即可。

操作三和五一起讲，这里都需要一个查询前第 $x$ 本书编号的函数，结合操作四的思想，我们可以直接获得一个确定的编号是第几本书，那么我对位置二分找位置，再映射到编号即可，操作五直接输出，操作三定位后交换一下即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=5e5+7;
const int M=5e5;
int n,m;
int a[N*3],tr[N*3],pos[N];
void upd(int x,int y){
	while(x<M*3){
		tr[x]+=y;
		x+=x&(-x);
	}
}
int query(int x){
	int ans=0;
	while(x){
		ans+=tr[x];
		x-=x&(-x);
	}
	return ans;
}
int rk(int x){
	int l=0,r=N*3,ans=0;
	while(l<=r){
		int mid=l+r>>1;
		if(query(mid)>=x) ans=mid,r=mid-1;
		else l=mid+1;
	}
	return a[ans];
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i+m];
		pos[a[i+m]]=i+m;
		upd(pos[a[i+m]],1);
	}
	int l=m,r=n+m;
	while(m--){
		string op; int x,y;
		cin>>op>>x;
		if(op[0]=='T'){
			upd(pos[x],-1);
			pos[x]=--l;
			upd(pos[x],1);
			a[pos[x]]=x;
		}
		else if(op[0]=='B'){
			upd(pos[x],-1);
			pos[x]=++r;
			upd(pos[x],1);
			a[pos[x]]=x;
		}
		else if(op[0]=='I'){
			cin>>y;
			if(query(pos[x])+y<=0||query(pos[x])+y>n) continue;
			int npos=rk(query(pos[x])+y);
			swap(a[pos[x]],a[pos[npos]]);
			swap(pos[x],pos[npos]);
		}
		else if(op[0]=='A') cout<<query(pos[x])-1<<'\n';
		else cout<<rk(x)<<'\n';
	}
	return 0;
}
```
::::info[亡语·二]
这不是一场体面的告别，我们不谈功名，也不许诺前程。

当世俗的潮水褪去，这片曾名为 OI 的滩涂上，留下的多是苍白的骨骸。我也曾经历过那场漫长的死亡——死在无数次失败的深夜，死在终于认清自己终究平庸的那一刻。我们谁都不曾真正超脱，在权衡利弊的天平上，那些患得患失的杂念，终会在无声的挣扎中化为一捧余灰。

我已走向尾声，但你，仍然可以渐行渐远。

没有鲜花的簇拥，也没有捷径的犒赏。我们都希望站在 NOI 的赛场上，坐在图灵班里，代表国家队出征那一次的 IOI。但于我而言，已经结束了。

我不想用虚妄的鸡汤去宽慰你们的未来。也许终有一日，你站在人声鼎沸的坦途，看着旁人轻而易举地拥吻世俗的圆满。那一刻，望着自己满手的茧与伤痕，你心中是否会掠过一丝悲凉：若我未曾在此处死过一次，如今会不会活得更轻巧些？亦或是等到你功成名就的那一天，庆幸自己迈入了 OI 的大门？

如果那个念头真的浮现，请你缄默。

那些看似被蹉跎的岁月，并非徒劳。死亡过的热望，会在你看透生活的荒谬后，以另一种静水流深的方式重生。你在这片荒原里走过的每一步，都已化作了你灵魂的骨相。因为只有见过极致的荒凉，往后人生里，你才能承载得起真正的辽阔。

我不愿你带着权衡利弊的算盘踏足这里，我愿你在这片名为 OI 的疆域里，去极致地纯粹，去毫无保留地参与。
::::
