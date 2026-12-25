考虑将碰撞分类：（以下以 `NWSE` 代表四个舰队，注意题面中北方舰队的坐标变化为 $y$ 坐标变小）
1. `N` 与 `S` 相撞，条件为 $x$ 坐标相等。
2. `W` 与 `E` 相撞，条件为 $y$ 坐标相等。
3. `N` 与 `W` 相撞，条件为 $x$ 坐标与 $y$ 坐标之和相等。
4. `S` 与 `E` 相撞，条件为 $x$ 坐标与 $y$ 坐标之和相等。
5. `N` 与 `E` 相撞，条件为 $x$ 坐标与 $y$ 坐标之差相等。
6. `S` 与 `W` 相撞，条件为 $x$ 坐标与 $y$ 坐标之差相等。

注意到船沉了以后不能再沉，那么每艘船只可能与同类型同条件中，方向不同且距离近的船相撞。（反之，则其中一艘会被其他船撞毁）。

考虑对于以上 $6$ 个类型，同样条件的建一个 `set`（使用其他 STL 并排序应该也可以），维护坐标与编号，编号需要离散化。则相撞的两艘船在按坐标排序后必然相邻，只需看方向是否不同即可。

处理出了所有可能相撞的船后，计算具体那些会相撞。将所有的相撞事件按照时间排序，同一时间相撞的船一起处理。则可以处理出第一波被撞的船。在有一批船被撞沉后，又会出现新的可能相撞的船（有新的船在 `set` 中相邻了）。

考虑使用优先队列进行维护相撞时间，动态排序。每次取出所有时间与队头相同的事件一起维护。每删去一个船，就尝试合并在同一条件内的相邻的船，并在 `set` 中将这艘船删去。

### code

其实做法是简单的，但是我的实现有点差。代码不建议参考。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=1000000000000000000;
int n,cnt;
set<pair<int,int> >NE[1000010],NW[1000010],SW[1000010],SE[1000010],NS[1000010],WE[1000010];
unordered_map<int,int>mp;
struct ship{
	int x,y,d;
}sh[1000010];
int to[1000010];
int getid(int x){
	if(!mp[x])
		mp[x]=++cnt;
	return mp[x];
}
pair<int,int>make_id(int x,int y){
	return make_pair(min(x,y),max(x,y));
}
priority_queue<pair<int,pair<int,int> >,vector<pair<int,pair<int,int> > >,greater<pair<int,pair<int,int> > > >q;
int died[1000010];
bool gettop(){
	while(!q.empty()){
		auto a=q.top();
		if(died[a.second.second]||died[a.second.first]){
			q.pop();
			continue;
		}
		return true;
	}
	return false;
}
vector<int>now;
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		int x,y;
		scanf("%lld%lld",&x,&y);
		char ch;
		cin>>ch;
		if(ch=='N'){
			NS[getid(x)].insert(make_pair(y,i));
			NW[getid(x+y)].insert(make_pair(x,i));
			NE[getid(x-y)].insert(make_pair(x,i));
			sh[i].d=1;
		}
		if(ch=='S'){
			NS[getid(x)].insert(make_pair(y,i));
			SW[getid(x-y)].insert(make_pair(x,i));
			SE[getid(x+y)].insert(make_pair(x,i));
			sh[i].d=2;
		}
		if(ch=='W'){
			WE[getid(y)].insert(make_pair(x,i));
			NW[getid(x+y)].insert(make_pair(x,i));
			SW[getid(x-y)].insert(make_pair(x,i));
			sh[i].d=3;
		}
		if(ch=='E'){
			WE[getid(y)].insert(make_pair(x,i));
			NE[getid(x-y)].insert(make_pair(x,i));
			SE[getid(x+y)].insert(make_pair(x,i));
			sh[i].d=4;
		}
		sh[i].x=x,sh[i].y=y;
	}
	for(int i=1;i<=cnt;i++){
		for(set<pair<int,int> >::iterator pl=NS[i].begin();pl!=NS[i].end();pl++){
			int val=pl->first,id=pl->second;
//			printf("%lld %lld\n",val,id);
			if(sh[id].d==2){
//			printf(" %lld %lld\n",val,id);
				set<pair<int,int> >::iterator p=pl;
				p++;
				if(p!=NS[i].end()&&sh[p->second].d==1){
//					printf("%lld %lld\n",id,p->second);
					q.push(make_pair((p->first-val)/2,make_id(id,p->second)));
				}
//				if(p!=)
			}
		}
		
		for(set<pair<int,int> >::iterator pl=WE[i].begin();pl!=WE[i].end();pl++){
			int val=pl->first,id=pl->second;
//			printf("%lld %lld\n",val,id);
			if(sh[id].d==4){
				set<pair<int,int> >::iterator p=pl;
				p++;
				if(p!=WE[i].end()&&sh[p->second].d==3){
//					printf("%lld %lld\n",id,p->second);
					q.push(make_pair((p->first-val)/2,make_id(id,p->second)));
				}
//				if(p!=)
			}
		}
		
		for(set<pair<int,int> >::iterator pl=NE[i].begin();pl!=NE[i].end();pl++){
			int val=pl->first,id=pl->second;
//			printf("%lld %lld\n",val,id);
			if(sh[id].d==4){
				set<pair<int,int> >::iterator p=pl;
				p++;
				if(p!=NE[i].end()&&sh[p->second].d==1){
//					printf("%lld %lld\n",id,p->second);
					q.push(make_pair(p->first-val,make_id(id,p->second)));
				}
//				if(p!=)
			}
		}
		
		for(set<pair<int,int> >::iterator pl=SE[i].begin();pl!=SE[i].end();pl++){
			int val=pl->first,id=pl->second;
//			printf("%lld %lld\n",val,id);
			if(sh[id].d==4){
				set<pair<int,int> >::iterator p=pl;
				p++;
				if(p!=SE[i].end()&&sh[p->second].d==2){
//					printf("%lld %lld\n",id,p->second);
					q.push(make_pair(p->first-val,make_id(id,p->second)));
				}
//				if(p!=)
			}
		}
		
		if(!NW[i].empty()){
			set<pair<int,int> >::iterator p=NW[i].end();
			p--;
			while(p!=NW[i].begin()){
				int val=p->first,id=p->second;
//				printf("%lld %lld\n",val,id);
				if(sh[p->second].d==3){
					set<pair<int,int> >::iterator pp=p;
					pp--;
					if(sh[pp->second].d==1){
//						printf("%lld %lld\n",id,pp->second);
						q.push(make_pair(val-pp->first,make_id(id,pp->second)));
					}
				}
				p--;
			}
		}
		
		if(!SW[i].empty()){
			set<pair<int,int> >::iterator p=SW[i].end();
			p--;
			while(p!=SW[i].begin()){
				int val=p->first,id=p->second;
//				printf("%lld %lld\n",val,id);
				if(sh[p->second].d==3){
					set<pair<int,int> >::iterator pp=p;
					pp--;
					if(sh[pp->second].d==2){
//						printf("%lld %lld\n",id,pp->second);
						q.push(make_pair(val-pp->first,make_id(id,pp->second)));
					}
				}
				p--;
			}
		}
	}
	q.push(make_pair(inf,make_id(0,0)));
	while(!q.empty()){
		gettop();
		int tim=q.top().first;
//		printf("%lld\n",tim);
		if(tim==inf)
			break;
		now.clear();
		while(1){
			gettop();
			auto tp=q.top();
			if(tp.first==tim){
//				printf("      %lld %lld\n",tp.second.first,tp.second.second);
				now.push_back(tp.second.first);
				now.push_back(tp.second.second);
				q.pop();
			}
			else break;
		}
		for(int i:now){
			if(died[i])continue;
//			printf("   i:%lld\n",i);
			died[i]=1;
			int x=sh[i].x,y=sh[i].y,d=sh[i].d;
			if(d==1){
				set<pair<int,int> >::iterator pre,nxt;
				pre=nxt=NS[getid(x)].find(make_pair(y,i));
				if(pre!=NS[getid(x)].end()){
					if(pre--!=NS[getid(x)].begin()&&++nxt!=NS[getid(x)].end()){
						if(sh[nxt->second].d==sh[i].d&&sh[pre->second].d!=sh[i].d){
							q.push(make_pair((nxt->first-pre->first)/2,make_id(nxt->second,pre->second)));
//							printf("   N->S %lld %lld\n",nxt->second,pre->second);
						}
					}
					NS[getid(x)].erase(make_pair(y,i));
				}
				
				pre=nxt=NW[getid(x+y)].find(make_pair(x,i));
				if(pre!=NW[getid(x+y)].end()){
					if(pre--!=NW[getid(x+y)].begin()&&++nxt!=NW[getid(x+y)].end()){
						if(sh[nxt->second].d!=sh[i].d&&sh[pre->second].d==sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   N->W %lld %lld\n",nxt->second,pre->second);
						}
					}
					NW[getid(x+y)].erase(make_pair(x,i));
				}
				
				pre=nxt=NE[getid(x-y)].find(make_pair(x,i));
				if(pre!=NE[getid(x-y)].end()){
					if(pre--!=NE[getid(x-y)].begin()&&++nxt!=NE[getid(x-y)].end()){
						if(sh[nxt->second].d==sh[i].d&&sh[pre->second].d!=sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   N->E %lld %lld\n",nxt->second,pre->second);
						}
					}
					NE[getid(x-y)].erase(make_pair(x,i));
				}
			}
			if(d==2){
				set<pair<int,int> >::iterator pre,nxt;
				pre=nxt=NS[getid(x)].find(make_pair(y,i));
				if(pre!=NS[getid(x)].end()){
					if(pre--!=NS[getid(x)].begin()&&++nxt!=NS[getid(x)].end()){
						if(sh[nxt->second].d!=sh[i].d&&sh[pre->second].d==sh[i].d){
							q.push(make_pair((nxt->first-pre->first)/2,make_id(nxt->second,pre->second)));
//							printf("   S->N %lld %lld\n",nxt->second,pre->second);
						}
					}
					NS[getid(x)].erase(make_pair(y,i));
				}
				
				pre=nxt=SW[getid(x-y)].find(make_pair(x,i));
				if(pre!=SW[getid(x-y)].end()){
					if(pre--!=SW[getid(x-y)].begin()&&++nxt!=SW[getid(x-y)].end()){
						if(sh[nxt->second].d!=sh[i].d&&sh[pre->second].d==sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   S->W %lld %lld\n",nxt->second,pre->second);
						}
					}
					SW[getid(x-y)].erase(make_pair(x,i));
				}
				
				pre=nxt=SE[getid(x+y)].find(make_pair(x,i));
				if(pre!=SE[getid(x+y)].end()){
					if(pre--!=SE[getid(x+y)].begin()&&++nxt!=SE[getid(x+y)].end()){
						if(sh[nxt->second].d==sh[i].d&&sh[pre->second].d!=sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   S->E %lld %lld\n",nxt->second,pre->second);
						}
					}
					SE[getid(x+y)].erase(make_pair(x,i));
				}
			}
			if(d==3){
				set<pair<int,int> >::iterator pre,nxt;
				pre=nxt=WE[getid(y)].find(make_pair(x,i));
				if(pre!=WE[getid(y)].end()){
					if(pre--!=WE[getid(y)].begin()&&++nxt!=WE[getid(y)].end()){
						if(sh[nxt->second].d==sh[i].d&&sh[pre->second].d!=sh[i].d){
							q.push(make_pair((nxt->first-pre->first)/2,make_id(nxt->second,pre->second)));
//							printf("   W->E %lld %lld\n",nxt->second,pre->second);
						}
					}
					WE[getid(y)].erase(make_pair(x,i));
				}
				
				pre=nxt=NW[getid(x+y)].find(make_pair(x,i));
				if(pre!=NW[getid(x+y)].end()){
					if(pre--!=NW[getid(x+y)].begin()&&++nxt!=NW[getid(x+y)].end()){
						if(sh[nxt->second].d==sh[i].d&&sh[pre->second].d!=sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   W->N %lld %lld\n",nxt->second,pre->second);
						}
					}
					NW[getid(x+y)].erase(make_pair(x,i));
				}
				
				pre=nxt=SW[getid(x-y)].find(make_pair(x,i));
				if(pre!=SW[getid(x-y)].end()){
					if(pre--!=SW[getid(x-y)].begin()&&++nxt!=SW[getid(x-y)].end()){
						if(sh[nxt->second].d==sh[i].d&&sh[pre->second].d!=sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   W->S %lld %lld\n",nxt->second,pre->second);
						}
					}
					SW[getid(x-y)].erase(make_pair(x,i));
				}
			}
			if(d==4){
				set<pair<int,int> >::iterator pre,nxt;
				pre=nxt=WE[getid(y)].find(make_pair(x,i));
				if(pre!=WE[getid(y)].end()){
					if(pre--!=WE[getid(y)].begin()&&++nxt!=WE[getid(y)].end()){
						if(sh[nxt->second].d!=sh[i].d&&sh[pre->second].d==sh[i].d){
							q.push(make_pair((nxt->first-pre->first)/2,make_id(nxt->second,pre->second)));
//							printf("   E->W %lld %lld\n",nxt->second,pre->second);
						}
					}
					WE[getid(y)].erase(make_pair(x,i));
				}
				
				pre=nxt=NE[getid(x-y)].find(make_pair(x,i));
				if(pre!=NE[getid(x-y)].end()){
					if(pre--!=NE[getid(x-y)].begin()&&++nxt!=NE[getid(x-y)].end()){
						if(sh[nxt->second].d!=sh[i].d&&sh[pre->second].d==sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   E->N %lld %lld\n",nxt->second,pre->second);
						}
					}
					NE[getid(x-y)].erase(make_pair(x,i));
				}
				
				pre=nxt=SE[getid(x+y)].find(make_pair(x,i));
				if(pre!=SE[getid(x+y)].end()){
					if(pre--!=SE[getid(x+y)].begin()&&++nxt!=SE[getid(x+y)].end()){
						if(sh[nxt->second].d!=sh[i].d&&sh[pre->second].d==sh[i].d){
							q.push(make_pair(nxt->first-pre->first,make_id(nxt->second,pre->second)));
//							printf("   E->S %lld %lld\n",nxt->second,pre->second);
						}
					}
					SE[getid(x+y)].erase(make_pair(x,i));
				}
			}
		} 
//		printf("\n");
	}
	for(int i=1;i<=n;i++)
		if(!died[i])
			printf("%lld\n",i);
	return 0;
}
```
::::
