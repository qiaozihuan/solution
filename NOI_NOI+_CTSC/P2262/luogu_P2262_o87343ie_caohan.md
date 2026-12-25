# 闲话

让人喜笑颜开 ~~血压升高~~ 的大模拟。

# 思路

相信读完题目，你会发现：

## 文件的

太简单，不讲了。

代码：

```cpp

class file
{
public:
	string name;
	int size;
	int state;//1=normal,2=upload
	folder* father;
	file(string name,int state,int size,folder* father)
	{
		this->father=father;
		this->name=name;
		this->size=size;
		this->state=state;
	}
private:

};
```

## 用户的
属性：名字，当前操作（状态），类型，当前下属的任务。

操作：在当前文件夹下，寻找文件、文件夹。

代码：

```cpp
class user
{
public: 
	string name;
	int type;//1==ul 2=dl 3=gst
	int state;//1=ul 2=dl 3=sc
	folder* place;
	task* nowtask;
	user(string name,int type,folder* place)
	{
		this->name=name;
		this->place=place;
		this->type=type;
		this->state=3;
		this->nowtask=nullptr;
	}
	file* findfile(string name)
	{
		for (std::vector<file*>::iterator i = place->sonfile.begin(); i != place->sonfile.end(); i++)
        {
            if ((*i)->name == name)return *i;
        }
        return nullptr;
	}
	folder* findfolder(string name)
	{
		for (std::vector<folder*>::iterator i=place->sonfolder.begin();i!=place->sonfolder.end();i++)
        {
            if ((*i)->name==name)return *i;
        }
		return nullptr;
	}
private:

};
```

## 文件夹的

属性：名字，当前状态（上传与否），父子关系。

操作：在自己辖区内寻找和添加文件和文件夹，自行维护文件夹的当前状态。

代码：

```cpp
class folder
{
public:
	string name;
	int size;
	int state;//1=normal,2=upload
	folder* father;
	vector<folder*> sonfolder;
	vector<file*> sonfile;
	file* findfile(string name)
	{
		for (std::vector<file*>::iterator i =sonfile.begin(); i != sonfile.end(); i++)
        {
            if ((*i)->name == name)return (*i);
        }
        return nullptr;
	}
	folder* findfolder(string name)
	{
		for (std::vector<folder*>::iterator i = sonfolder.begin(); i != sonfolder.end(); i++)
        {
            if ((*i)->name == name)return (*i);
        }
        return nullptr;
	}
	void addfile(file* newfile)
	{
		folder* now=this;
		while(now->father)
		{
			now->size+=newfile->size;
			now=now->father;
		}
		if(!this->father)this->size+=newfile->size;
		this->sonfile.push_back(newfile);
	}
	void addfolder(folder* now)
	{
		this->sonfolder.push_back(now);
	}
	void update()
	{
		bool flag=false;
        for (std::vector<file*>::iterator i=this->sonfile.begin();i!=this->sonfile.end();i++)
        {
            if ((*i)->state!=1)
            {
                flag=1;
                break;
            }
        }
        if (!flag)this->state=1;
	}
	bool check()
	{
		for (std::vector<folder*>::iterator i = sonfolder.begin(); i != sonfolder.end(); i++)
            if (!(*i)->check())
                return 0;
		
        return (this->state==1);
	}
	folder(string name,folder* father)
	{
		this->name=name;
		this->size=0;
		this->state=1;
		this->father=father;
	}
private:

};
```



## 任务的

属性：领取人，是否存在，剩余大小，任务种类，所辖文件文件夹（上传的文件，文件夹），上次刷新时间。

操作：重载以支持按刷新时间的排序（把小于号设为按上次刷新时间从小到大排序）。

代码：

```cpp
class task
{
public:
	user* creator;
	int sizeleft;
	int lastflushtime;
	int exist;//1=yes 0=no
	int type;//1==ul,2==dl(movetype)
	int datatype;//1=file 2=folder
	file* datafile;
	folder* datafolder;
	task(user* creator,int size,int st)
	{
		this->creator=creator;
		this->sizeleft=size;
		this->lastflushtime=st;
		this->exist=1;
		this->type=2;
		this->datatype=0;
		this->datafile=nullptr;
		this->datafolder=nullptr;
		creator->nowtask=this;
	}
	task(user* creator,int st,file* now)
	{
		this->creator=creator;
		this->sizeleft=now->size;
		this->lastflushtime=st;
		this->exist=1;
		this->type=1;
		this->datatype=1;
		this->datafile=now;
		this->datafolder=nullptr;
		creator->nowtask=this;
	}
	task(user* creator,int st,folder* now)
	{
		this->creator=creator;
		this->sizeleft=now->size;
		this->lastflushtime=st;
		this->exist=1;
		this->datatype=2;
		this->type=1;
		this->datafile=nullptr;
		this->datafolder=now;
		creator->nowtask=this;
	}
	bool operator < (task now)
	{
		return this->lastflushtime<now.lastflushtime;
	}
private:

};
```



## 服务器的

属性：当前时间，最大：流量、载客量、单人最大流量，实时：客量，用户流量，任务量，单人不限最大流速（最大流量除以实时任务量），（可外挂，可内放：根目录，用户组，任务列表）

操作：维护实时流量，维护任务（理论上嫌这个类长可外挂），寻找用户（同上）。

代码：

```cpp
class server
{
public:
	int maxusernum;
	int usermaxflux;
	int servermaxflux;

	int timecount;
	
	int usercurrentmaxflux;
	int usercurrentflux;

	int usercurrenttotal;
	int usertaskcurrenttotal;
	void updateflux()
	{
		this->usercurrentmaxflux=0;
		if(this->usertaskcurrenttotal!=0)
		{
			this->usercurrentmaxflux=this->servermaxflux/this->usertaskcurrenttotal;
		}
		this->usercurrentflux=min(this->usercurrentmaxflux,this->usermaxflux);
	}
	void updatetask()
	{
		for (std::set<task*>::iterator iter=tasks.begin();iter!=tasks.end();)
        {
            task* i=*iter;
            if (i->exist==0)
            {
                iter=tasks.erase(iter);
                continue;
            }
            i->sizeleft=i->sizeleft-(this->timecount-i->lastflushtime)*this->usercurrentflux;
            i->lastflushtime=this->timecount;
            if (i->sizeleft<=0)
            {
                if (i->type==1)
                {
                    if (i->datatype==1)
                    {
                        i->datafile->state=1;
                        i->datafile->father->update();
                    }
                    else
                    {
                        i->datafolder->state=1;
                    }
                }
                if (i->creator->state!=3)
                {
                    this->usertaskcurrenttotal--;
                }
                i->creator->state=3;
                i->creator->nowtask=nullptr;
                iter=tasks.erase(iter);
                continue;
            }
            iter++;
        }
		//cout<<"\n at time of "<<this->timecount<<" task update complete the situation are as follow:\n";
		//for(set<task*>::iterator it=tasks.begin();it!=tasks.end();it++)
		//{
		//	task* now=*it;
		//	if(now->datatype==1)
		//	{
		//		cout<<now->creator->name<<" "<<now->datafile->name<<" "<<now->datafile->father->name<<" "<<now->sizeleft<<"\n";
		//	}
		//	if(now->datatype!=1)
		//	{
		//		cout<<now->creator->name<<" "<<now->datafolder->name<<" "<<now->sizeleft<<"\n";
		//	}
		//}
	}
	user* finduser(string name)
	{
		for(std::vector<user*>::iterator i=users.begin();i!=users.end();i++)
		{
			if((*i)->name==name)
			{
				return *i;
			}
		}
		return nullptr;
	}
private:

};
```

## 六大操作

链接：检查同名连接人是否存在，当前连接数量是否超过限制。

若通过，新建用户，推入集中用户的 vector 并将当前用户数加一。

代码：

```cpp

string connect(string name,int type)
{	
	string mission="connect: ";
	user* nowuser=ftp.finduser(name);
	if(nowuser)
	{
		//return mission+"user appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(ftp.usercurrenttotal>=ftp.maxusernum)
	{
		//return mission+"user number check uncomplete\n";
		return "unsuccess\n";
	}
	user* now=new user(name,type,&root);
	users.push_back(now);
	ftp.usercurrenttotal++;
	//return mission+"user "+name+" log in complete\n";
	return "success\n";
}
```



退出：检查同名连接人是否存在，当前连接数量是否低于限制。

若通过，从数组中删除用户，将用户的下属任务直接切断（将是否存在置零），减少用户数和实时任务数。

代码：

```cpp
string quit(string name)
{
	string mission="quit: ";
	user* nowuser=ftp.finduser(name);
	if(!nowuser)
	{
		//return mission+"user appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(nowuser->nowtask)
	{
		nowuser->nowtask->exist=0;
	}
	if(nowuser->state!=3)
	{
		ftp.usertaskcurrenttotal--;
	}
	
     for (std::vector<user*>::iterator i = users.begin(); i != users.end(); i++) {
       if ((*i)->name == nowuser->name) {
            users.erase(i);
        	break;
   		}
    }
	ftp.usercurrenttotal--;
	//return mission+"user "+name+" log out complete\n";
	return "success\n";
}
```



进入文件夹：检查文件夹存在，用户存在，用户状态为浏览，文件夹状态为正常。

若通过，直接改变位置。

代码：

```cpp
string cd(string name,string foldername)
{
	string mission="cd: ";
	user* nowuser=ftp.finduser(name);
	if(!nowuser)
	{
		//return mission+"user appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(nowuser->state!=3)
	{
		return "unsuccess\n";
	}
	folder* nowfolder=nowuser->findfolder(foldername);
	if(!nowfolder)
	{
		//return mission+"son folder appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(nowfolder->state!=1)
	{
		//return mission+"son folder state check uncomplete\n";
		return "unsuccess\n";
	}
	nowuser->place=nowfolder;
	//return mission+"user "+name+" go to "+foldername+" complete\n";
	return "success\n";
}
```



回溯一层：检查文件夹存在（当前文件夹是根目录就不行），用户存在，用户状态为浏览，文件夹状态为正常。

若通过，直接改变位置。

代码：

```cpp
string cd2(string name)
{
	string mission="cd2: ";
	user* nowuser=ftp.finduser(name);
	if(!nowuser)
	{
		//return mission+"user appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(!nowuser->place->father)
	{
		//return mission+"user root place check uncomplete\n";
		return "unsuccess\n";
	}
	nowuser->place=nowuser->place->father;
	//return mission+"user "+name+" go to"+"fatherplace"+" complete\n";
	return "success\n";
}
```



下载：检查文件夹、文件存在，用户存在，用户状态为浏览，用户为下载用户，文件夹、文件状态为正常。

代码：

```cpp
string download(string name,string filename)
{
	string mission="download: ";
	user* nowuser=ftp.finduser(name);
	if(!nowuser)
	{
		//return mission+"user appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(nowuser->type!=2||nowuser->state!=3)
	{
		//return mission+"user type/state/task check uncomplete\n";
		return "unsuccess\n";
	}
	file* nowfile=nowuser->findfile(filename);
	if(nowfile)
	{
		if(nowfile->state!=1)
		{
			//return mission+"user "+name+" download folder "+filename+" state check uncomplete (state is "+(nowfile->state==2?"uploading":"normal")+")\n";
			return "unsuccess\n";
		}
		task* newtask=new task(nowuser,ftp.timecount,nowfile);
		tasks.insert(newtask);
		nowuser->state=2;
		ftp.usertaskcurrenttotal++;
		//return mission+"user "+name+" download file "+filename+" complete\n";
		return "success\n";
	}
	folder* nowfolder=nowuser->findfolder(filename);
	if(nowfolder)
	{
		if(nowfolder->state!=1)
		{
			return "unsuccess\n";
		}
		task* newtask=new task(nowuser,ftp.timecount,nowfolder);
		tasks.insert(newtask);
		nowuser->state=2;
		ftp.usertaskcurrenttotal++;
		//return mission+"user "+name+" download folder "+filename+" complete\n";
		return "success\n";
	}
	//return mission+"no file/folder as name of "+filename+" appear\n";
	return "unsuccess\n";
}
```



若通过，新建任务，上传必须信息，将其加入任务表，将用户变成下载状态，让任务加一。

代码：

```cpp
string download(string name,string filename)
{
	string mission="download: ";
	user* nowuser=ftp.finduser(name);
	if(!nowuser)
	{
		//return mission+"user appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(nowuser->type!=2||nowuser->state!=3)
	{
		//return mission+"user type/state/task check uncomplete\n";
		return "unsuccess\n";
	}
	file* nowfile=nowuser->findfile(filename);
	if(nowfile)
	{
		if(nowfile->state!=1)
		{
			//return mission+"user "+name+" download folder "+filename+" state check uncomplete (state is "+(nowfile->state==2?"uploading":"normal")+")\n";
			return "unsuccess\n";
		}
		task* newtask=new task(nowuser,ftp.timecount,nowfile);
		tasks.insert(newtask);
		nowuser->state=2;
		ftp.usertaskcurrenttotal++;
		//return mission+"user "+name+" download file "+filename+" complete\n";
		return "success\n";
	}
	folder* nowfolder=nowuser->findfolder(filename);
	if(nowfolder)
	{
		if(nowfolder->state!=1)
		{
			return "unsuccess\n";
		}
		task* newtask=new task(nowuser,ftp.timecount,nowfolder);
		tasks.insert(newtask);
		nowuser->state=2;
		ftp.usertaskcurrenttotal++;
		//return mission+"user "+name+" download folder "+filename+" complete\n";
		return "success\n";
	}
	//return mission+"no file/folder as name of "+filename+" appear\n";
	return "unsuccess\n";
}
```

上传：检查文件、文件夹不存在，用户存在，用户状态为浏览，用户为上传用户。

若通过，新建任务和文件、文件夹，上传必须信息，建立父子关系，将其加入任务表，将用户变成上传状态，让任务加一。

代码：

```cpp
string upload(string username,string filename,int size)
{
	string mission="upload: ";
	user* nowuser=ftp.finduser(username);
	if(!nowuser)
	{
		//return mission+"user appear check uncomplete\n";
		return "unsuccess\n";
	}
	if(nowuser->type!=1||nowuser->state!=3)
	{
		//return mission+"user type/task/state number check uncomplete\n";
		return "unsuccess\n";
	}
	file* nowfile=nowuser->findfile(filename);
	folder* nowfolder=nowuser->findfolder(filename);
	if(nowfile||nowfolder)
	{
		//return mission+"file/folder as name of "+filename+" have appeared\n";
		return "unsuccess\n";
	}
	if(size==0)
	{
		folder* newfolder=new folder(filename,nowuser->place);
		newfolder->state=2;
		nowuser->place->addfolder(newfolder);
		task* newtask=new task(nowuser,ftp.timecount,newfolder);
		nowuser->state==1;
		ftp.usertaskcurrenttotal++;
		tasks.insert(newtask);
		//return mission+"user "+username+" upload folder "+filename+" complete\n";
		return "success\n";
	}
	if(size!=0)
	{
		file* newfile=new file(filename,2,size,nowuser->place);
		nowuser->place->addfile(newfile);
		nowuser->place->state=2;
		task* newtask=new task(nowuser,ftp.timecount,newfile);
		nowuser->state==1;
		ftp.usertaskcurrenttotal++;
		tasks.insert(newtask);
		//return mission+"user "+username+" upload file "+filename+" complete\n";
		return "success\n";
	}
}
```

文件，文件夹等这些可以用 class 就是类，来完成。

其余函数可放在外面。

# 注意

- 不要用当时的速度来错误断定任务全部时间的速度，要将速度随时变化。

- 一定要在每一次操作前确认用户和文件、文件夹的状态，类型，权限。

- 部分数据错误（第五，第九，第十）。

- 多把任务和上传速度刷新几遍。

- 速率的计算是总速率除上任务的数量，而不是人的数量。

# 总代码

[在这里](https://www.luogu.com.cn/paste/lnfvgofi)
