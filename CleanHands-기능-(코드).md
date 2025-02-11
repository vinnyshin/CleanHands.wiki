## **CleanHands**의 기능

- 손 씻기 독촉 : Timer
    
    ```swift
    let pathogenCreateInterval:Double = 60
    
    // 타이머 시작, 1분 마다 onTimePassed 호출 
    func startTimer() {
        Timer.scheduledTimer(timeInterval: pathogenCreateInterval, target: self, selector: #selector(onTimePassed), userInfo: nil, repeats: true)
    }
    
    @objc func onTimePassed() {
        let currentDate = Date()
        let expectedPathongenNumber = Int(currentDate.timeIntervalSince(User.userState.handState.lastWashTime)/pathogenCreateInterval)
    
        if (expectedPathongenNumber < pathogenImageList.count) {
            for i in pathogenImageList {
                i.removeFromSuperview()
            }
            flushPathogenImageList()
        }
        if (pathogenImageList.count != User.userState.currentPathogenCountList.count) {
            if (pathogenImageList.count == 0) {
                createPathogen(numberOfCreate: User.userState.currentPathogenCountList.count, applyCountList: false)
            }
            else {
                print("unexpected bug");
            }
        }
        if (pathogenImageList.count < expectedPathongenNumber)  {
            createPathogen(numberOfCreate: expectedPathongenNumber - pathogenImageList.count, applyCountList: true)
        }
        updateUI()
        saveUserState()
    }
    
    func updateUI() {
        let timeInterval = Date().timeIntervalSince(User.userState.handState.lastWashTime)
        let hour = Int(timeInterval/3600)
        let min = (Int(timeInterval) % 3600)/60
        if (hour > 23) {
            washButton.isEnabled = true
            explainText.text = "마지막으로 손을 씻은 지 오랜 시간이 지났습니다.\n\(currentPathogenCount) 마리의 세균을 서둘러 씻어내세요!" 
        } else if (pathogenImageList.count >= dirtyPathogenNumber){
            washButton.isEnabled = true
            explainText.text = "마지막으로 손을 씻은 지 \(hour)시간 \(min)분 지났습니다. \n\(currentPathogenCount) 마리의 세균을 서둘러 씻어내세요!"
        } else {
            washButton.isEnabled = false
            explainText.text = "손이 깨끗해요!"
        }
    }
    
    // 시간이 지나며 랜덤 위치에 세균 이미지 생성 
    func createPathogen(numberOfCreate number:Int, applyCountList:Bool) {
        view.layoutIfNeeded()
        let imageLeftX = handImageView.frame.minX
        let imageUpY = handImageView.frame.minY
        let devidedImageWidth = Int(handImageView.frame.size.width/7)
            
        for _ in Range(1...number) {
            if (pathogenImageList.count >= maxPathogenNum) {
                break
            }
            let pathogenView = UIImageView(image: pathogenImage)
            var randomWidthIndex = widthGererater.nextInt()
            if (randomWidthIndex < 0) {
                randomWidthIndex = 0
            }
            if (randomWidthIndex > 6) {
                randomWidthIndex = 6
            }
            let widthRange = Range(devidedImageWidth * randomWidthIndex...devidedImageWidth * (randomWidthIndex + 1))
            let randomWidth = Int.random(in: widthRange)
            let heightRange = getRandomPositionRange(widthIndex: randomWidthIndex)  // 손 모양에 맞춰 세균을 생성하기 위한 함수
                
            let x = UInt32(randomWidth) + UInt32(imageLeftX)
            let y = Int.random(in: heightRange) + Int(imageUpY)
            pathogenView.frame = CGRect(x: Int(x), y: y, width: 10, height: 10)
            self.view.addSubview(pathogenView)
    
            if (applyCountList) {
                addPathogenImageList(imageView: pathogenView)
            } else {
                pathogenImageList.append(pathogenView)
            }
            User.userState.handState.pathogenAmount = currentPathogenCount
        }
    }
    ```
    
    ```swift
    // 손 씻기 버튼을 눌렀을 때 
    
    func removePathogen() {
        User.userState.handState.lastWashTime = Date()
        capturedPathogenDic = [Pathogen:Int]()
        var iter = 0
        for i in pathogenImageList {
            getRandomPathogen(User.userState.currentPathogenCountList[iter])
            iter += 1
            i.removeFromSuperview()
        }
        let newWashData = WashData(date: Date(), capturedPathogenDic: capturedPathogenDic)
        User.userState.washDataList.append(newWashData)
    
        for (capturedPathogen, number) in capturedPathogenDic {
            if (User.userState.pathogenDic[capturedPathogen] != nil) {
                User.userState.pathogenDic[capturedPathogen]! += number
            } else {
                User.userState.pathogenDic[capturedPathogen] = number
            }
        }
        AchievementManager.updateAchievement()
        AchievementManager.compeleteAchievement()
        flushPathogenImageList()
    }
    
    func flushPathogenImageList(){
        pathogenImageList = Array<UIImageView>()
        User.userState.currentPathogenCountList = Array<Int>()
    }
    ```
    
- 손 씻기 통계 : Charts
    
    ```swift
    // 손 씻은 횟수 일별 그래프 표시 
    
    func makeChartData(){
        var numList: [Int]
        if (state == ChartState.CUR_WEEK){
            numList = numWashLists[ChartState.CUR_WEEK.rawValue]
        } else if (state == ChartState.PREV_WEEK){
            numList = numWashLists[ChartState.PREV_WEEK.rawValue]
        } else {
            numList = numWashLists[ChartState.PPREV_WEEK.rawValue]
        }
        var dataEntries :[BarChartDataEntry] = []// 차트에 넣을 데이터(요일별 손 씻은 횟수)
            
        for i in 0..<numList.count {
            let dataEntry = BarChartDataEntry(x: Double(i), y: Double(numList[i]))
            dataEntries.append(dataEntry)
         }
             
        // 데이터엔트리와 라벨을 이용하여 데이터셋 만들기
        let curChartDataSet = BarChartDataSet(entries: dataEntries)
        curChartDataSet.highlightEnabled = false
        curChartDataSet.colors = [UIColor(red: 178/255, green: 211/255, blue: 227/255, alpha: 1)]
        curChartDataSet.valueFormatter = DigitValueFormatter()
        curChartDataSet.drawValuesEnabled = false
        curChartData = BarChartData(dataSet: curChartDataSet)
        curChartData?.barWidth = curChartData!.barWidth * 0.65
        
        barChartView.data = curChartData  // 이해를 돕기 위해 추가된 코드입니다
    }
    ```
    
    ```swift
    // 평균 손 씻은 횟수, 퇴치한 세균 수, 총 손 씻은 횟수 표시
    
    private func setInfoLabels(){
        let numList = numWashLists[state!.rawValue]
        let washList = washDataLists[state!.rawValue]
        let sumNumWash = numList.reduce(0, {(s1: Int, s2: Int) -> Int in
            return s1 + s2
        })
        var avgNumWash : Int
            
        if (state == ChartState.CUR_WEEK){
            avgNumWash = sumNumWash / (criteriaFromWeekday(today: today) + 1)
        } else {
            avgNumWash = sumNumWash / numList.count
        }
        let catchedDictList = washList.map({ (data: WashData) -> [Pathogen : Int] in
            return data.capturedPathogenDic
        })
        var sumNumCatched = 0
        catchedDictList.forEach {
            let sumOfOneDictValue = $0.values.reduce(0, {(s1: Int, s2: Int) -> Int in
                return s1 + s2
            })
            sumNumCatched += sumOfOneDictValue
        }
        avgWashNumLabel.text = String(avgNumWash)
        catchedPathoganNumLabel.text = String(sumNumCatched)
        numCleanHandLabel.text = String(numList.reduce(0,{
            $0 + $1
        }))
    }
    ```
    
- 박멸한 세균 목록 : tableView
    
    ```swift
    // 목록 업데이트
    static func addAvailablePathogens() {
        for pathogen in pathogenList {
            if (!userState.availablePathogens.contains(pathogen) && pathogen.requireSatisfied) {
                userState.availablePathogens.append(pathogen)
            }
        }
    }
    
    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "CollectionCell", for: indexPath) as! CollectionCell
            
        // dummyPathoganDic의 시작 index부터 indexpath.row만큼 떨어진 index를 가져온다.
        let index = User.userState.pathogenDic.index(User.userState.pathogenDic.startIndex, offsetBy: indexPath.row)
        cell.item = User.userState.pathogenDic.keys[index]
            
        return cell
    }
    
    // * 일부 코드가 생략되었습니다 * 
    class CollectionCell : UITableViewCell {
        
        @IBOutlet weak var pathogenLabel: UILabel!
        @IBOutlet weak var exterminationCountLabel: UILabel!
        @IBOutlet weak var pathogenImage: UIImageView!
        
        var item: Pathogen? {
            didSet {
                guard let pathogen = item else { return }
                pathogenImage.image = UIImage(named: pathogen.image)
    
                let attributedPathogenNameString = NSMutableAttributedString()
                    .normal(pathogen.name, fontSize: 17)
                pathogenLabel.attributedText = attributedPathogenNameString
    
                if let exterminationCount = User.userState.pathogenDic[pathogen] {
                    let attributedExterminationCountString = NSMutableAttributedString().normal("\(exterminationCount) 마리 박멸", fontSize: 13)
                    exterminationCountLabel.attributedText = attributedExterminationCountString
                }
            }
        }
    }
    ```
    
- 세균 퇴치 업적 : tableView
    
    ```swift
    // 업적 업데이트 
    static func updateAchievement () {
        var changed = false
        for achievement in User.userState.achievementManager.entireAchievements {
            if (achievement.appeared) {
                User.userState.achievementManager.appearedAchievements.append(achievement)
                if let index = User.userState.achievementManager.entireAchievements.firstIndex(of: achievement) {
                    User.userState.achievementManager.entireAchievements.remove(at: index)
                }
                changed = true
            }
        }
        if (changed) {
            compeleteAchievement()
        }
    }
    
    // 업적 완료 
    static func compeleteAchievement() {
        var changed = false
        for var achievement in User.userState.achievementManager.appearedAchievements {
            if (achievement.completed) {
                achievement.completeDate = Date()
                User.userState.achievementManager.completedAchievements.append(achievement)
                if let index = User.userState.achievementManager.appearedAchievements.firstIndex(of: achievement) {
                    User.userState.achievementManager.appearedAchievements.remove(at: index)
                }
                changed = true
            }
        }
        if (changed) {
            User.addAvailablePathogens()
            updateAchievement()
        }
    }
    
    // 업적 표시 
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let appearedCount = User.userState.achievementManager.appearedAchievements.count
        var achievement:Achievement
        if (indexPath.section >= appearedCount) {
            achievement = User.userState.achievementManager.completedAchievements[indexPath.section-appearedCount]
        } else {
            achievement = User.userState.achievementManager.appearedAchievements[indexPath.section]
        }
        if indexPath.row == 0 {
            let cell = tableView.dequeueReusableCell(withIdentifier: "achievementCell", for: indexPath) as! AchievementCell
            cell.item = achievement
            return cell
        } else {
            let cell = tableView.dequeueReusableCell(withIdentifier: "descriptionCell", for: indexPath) as! AchievementDescriptionCell
            cell.item = achievement
            return cell
        }
    }
    
    class AchievementCell:UITableViewCell {
        
        @IBOutlet weak var nameLabel: UILabel!
        @IBOutlet weak var dateLabel: UILabel!
    
        var item:Achievement? {
            didSet {
                nameLabel.text = item?.name
                
                if item!.completed {
                    dateLabel.text = "완료"
                } else {
                    var userPathogenCount = 0
                    var neededPathogenCount = 0
                    for (pathogen, number) in item!.completeConditions {
                        neededPathogenCount += number
                        if var count = User.userState.pathogenDic[pathogen] {
                            if (count > number) { count = number }
                            userPathogenCount += count
                        }
                    }
                    let completePercetage = Int(Float(userPathogenCount)/Float(neededPathogenCount) * 100)
                    dateLabel.text = "\(completePercetage)%"
                }
            }
        }
    }
    
    class AchievementDescriptionCell:UITableViewCell {
    
        @IBOutlet weak var descLabel: UILabel!
    
        var item:Achievement? {
            didSet{
                var descString = item!.description + "\n"
                for (pathogen, number) in item!.completeConditions {
                    var userPathogenCount = 0
                    if let count = User.userState.pathogenDic[pathogen] {
                        userPathogenCount = count
                    }
                    if (userPathogenCount >= number) {
                        userPathogenCount = number
                    }
                    descString += "\n" + pathogen.name + ": (\(userPathogenCount)/\(number))"
                }
                if (item!.completed) {
                    let date = item?.completeDate?.description
                    let formatedDate = date?.split(separator: " ")[0]
                    let dateString :String = formatedDate?.description ?? ""
                    descString += "\n날짜: \(dateString)"
                }
                descLabel.text = descString
            }
        }
    }
    ```
    
- 손 씻기 푸시알림, 방해금지 모드 온오프 : UserNotifications
    
    ```swift
    func scheduleNotification() {
        let center = UNUserNotificationCenter.current()
        let content = UNMutableNotificationContent()
        content.title = "손이 더러워요!"
        content.body = "손을 안씻은지 오래됐어요! 손을 씻어주세요."
        content.categoryIdentifier = "alarm"
        content.sound = UNNotificationSound.default
            
        let presetAlarms = ["30분", "1시간", "1시간 30분", "2시간", "2시간 30분", "3시간", "3시간 30분", "4시간"]
        var interval: Int = 0
            
        if let time = delegate?.time {
            if time == presetAlarms[0] {
                interval = 1800
            } else if time == presetAlarms[1] {
                interval = 1800 * 2
            } else if time == presetAlarms[2] {
                interval = 1800 * 3
            } else if time == presetAlarms[3] {
                interval = 1800 * 4
            } else if time == presetAlarms[4] {
                interval = 1800 * 5
            } else if time == presetAlarms[5] {
                interval = 1800 * 6
            } else if time == presetAlarms[6] {
                interval = 1800 * 7
            } else if time == presetAlarms[7] {
                interval = 1800 * 8
            } else {
                // default time is 2 hours
                interval = 1800 * 4
            }
        }
        let now = Date()
        var i = interval
            
        while true {
            let date: Date = now + TimeInterval(i)
                
            if isDoNotDisturbOn {    
                let fromTime = User.userState.doNotDisturbFrom!
                let toTime = User.userState.doNotDisturbTo!
    
                if fromTime <= date && date <= toTime {
                    i = i + interval
                    if i > 86400 {
                        break
                    }
                    continue
                }
            }
            let dateComponents = Calendar.current.dateComponents([.hour, .minute], from: date)
            let trigger = UNCalendarNotificationTrigger(dateMatching: dateComponents, repeats: true)
            let request = UNNotificationRequest(identifier: UUID().uuidString, content: content, trigger: trigger)
            center.add(request)
                
            i = i + interval
            if i > 86400 { break }
        }
    }
    ```