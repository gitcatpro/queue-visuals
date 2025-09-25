<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Queue Visualization</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: white;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.1);
            padding: 30px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
        }
        
        h1 {
            text-align: center;
            margin-bottom: 30px;
            font-size: 2.5em;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .queue-container {
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 30px 0;
            min-height: 120px;
        }
        
        .queue-label {
            margin: 0 20px;
            font-weight: bold;
            font-size: 1.2em;
        }
        
        .queue-box {
            display: flex;
            min-width: 400px;
            min-height: 80px;
            border: 3px solid #fff;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.2);
            overflow: hidden;
            position: relative;
        }
        
        .queue-item {
            width: 60px;
            height: 80px;
            margin: 0;
            background: linear-gradient(45deg, #ff6b6b, #ff8e8e);
            border-right: 2px solid rgba(255, 255, 255, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 1.1em;
            animation: slideIn 0.5s ease-out;
            transition: all 0.3s ease;
        }
        
        .queue-item:hover {
            background: linear-gradient(45deg, #ff5252, #ff7979);
            transform: scale(1.05);
        }
        
        .queue-item.removing {
            animation: slideOut 0.5s ease-in forwards;
        }
        
        @keyframes slideIn {
            from {
                transform: translateX(100px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }
        
        @keyframes slideOut {
            from {
                transform: translateX(0);
                opacity: 1;
            }
            to {
                transform: translateX(-100px);
                opacity: 0;
            }
        }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        button {
            padding: 12px 25px;
            border: none;
            border-radius: 25px;
            font-size: 1.1em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .enqueue-btn {
            background: linear-gradient(45deg, #4CAF50, #45a049);
            color: white;
        }
        
        .enqueue-btn:hover {
            background: linear-gradient(45deg, #45a049, #4CAF50);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(76, 175, 80, 0.4);
        }
        
        .dequeue-btn {
            background: linear-gradient(45deg, #f44336, #e53935);
            color: white;
        }
        
        .dequeue-btn:hover {
            background: linear-gradient(45deg, #e53935, #f44336);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(244, 67, 54, 0.4);
        }
        
        .clear-btn {
            background: linear-gradient(45deg, #ff9800, #f57c00);
            color: white;
        }
        
        .clear-btn:hover {
            background: linear-gradient(45deg, #f57c00, #ff9800);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 152, 0, 0.4);
        }
        
        .info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }
        
        .info-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            border: 2px solid rgba(255, 255, 255, 0.2);
        }
        
        .info-card h3 {
            margin: 0 0 10px 0;
            color: #FFE082;
        }
        
        .operations {
            margin: 30px 0;
            background: rgba(0, 0, 0, 0.2);
            padding: 20px;
            border-radius: 15px;
        }
        
        .operation {
            margin: 10px 0;
            padding: 10px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            border-left: 4px solid #4CAF50;
        }
        
        .empty-queue {
            display: flex;
            align-items: center;
            justify-content: center;
            font-style: italic;
            color: rgba(255, 255, 255, 0.6);
            height: 80px;
        }
        
        .input-container {
            display: flex;
            align-items: center;
            gap: 10px;
            justify-content: center;
            margin: 20px 0;
        }
        
        .input-container input {
            padding: 10px 15px;
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-radius: 20px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            font-size: 1.1em;
            width: 100px;
        }
        
        .input-container input::placeholder {
            color: rgba(255, 255, 255, 0.6);
        }
        
        .arrow {
            font-size: 2em;
            color: #FFE082;
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🔄 Interactive Queue Visualization</h1>
        
        <div class="input-container">
            <input type="text" id="itemInput" placeholder="Enter item" maxlength="3">
            <button class="enqueue-btn" onclick="enqueue()">Enqueue (Add)</button>
        </div>
        
        <div class="queue-container">
            <div class="queue-label">
                FRONT<br>
                <span class="arrow">←</span><br>
                <small>(Dequeue)</small>
            </div>
            
            <div class="queue-box" id="queueBox">
                <div class="empty-queue">Queue is empty</div>
            </div>
            
            <div class="queue-label">
                REAR<br>
                <span class="arrow">←</span><br>
                <small>(Enqueue)</small>
            </div>
        </div>
        
        <div class="controls">
            <button class="dequeue-btn" onclick="dequeue()">Dequeue (Remove)</button>
            <button class="clear-btn" onclick="clearQueue()">Clear Queue</button>
            <button class="enqueue-btn" onclick="addExample()">Add Example Items</button>
        </div>
        
        <div class="info">
            <div class="info-card">
                <h3>Size</h3>
                <div id="size">0</div>
            </div>
            <div class="info-card">
                <h3>Front Item</h3>
                <div id="front">None</div>
            </div>
            <div class="info-card">
                <h3>Rear Item</h3>
                <div id="rear">None</div>
            </div>
            <div class="info-card">
                <h3>Operations</h3>
                <div id="operations">0</div>
            </div>
        </div>
        
        <div class="operations">
            <h3>Recent Operations:</h3>
            <div id="operationsList">No operations yet</div>
        </div>
    </div>

    <script>
        let queue = [];
        let operationCount = 0;
        let operationsList = [];

        function updateDisplay() {
            const queueBox = document.getElementById('queueBox');
            const sizeElement = document.getElementById('size');
            const frontElement = document.getElementById('front');
            const rearElement = document.getElementById('rear');
            const operationsElement = document.getElementById('operations');
            
            // Update queue visual
            if (queue.length === 0) {
                queueBox.innerHTML = '<div class="empty-queue">Queue is empty</div>';
            } else {
                queueBox.innerHTML = queue.map(item => 
                    `<div class="queue-item">${item}</div>`
                ).join('');
            }
            
            // Update info cards
            sizeElement.textContent = queue.length;
            frontElement.textContent = queue.length > 0 ? queue[0] : 'None';
            rearElement.textContent = queue.length > 0 ? queue[queue.length - 1] : 'None';
            operationsElement.textContent = operationCount;
        }

        function addOperation(operation) {
            operationsList.unshift(operation);
            if (operationsList.length > 5) {
                operationsList = operationsList.slice(0, 5);
            }
            
            const operationsListElement = document.getElementById('operationsList');
            operationsListElement.innerHTML = operationsList.map(op => 
                `<div class="operation">${op}</div>`
            ).join('');
        }

        function enqueue() {
            const input = document.getElementById('itemInput');
            const item = input.value.trim();
            
            if (item === '') {
                alert('Please enter an item to add to the queue!');
                return;
            }
            
            if (queue.length >= 10) {
                alert('Queue is full! (Maximum 10 items for visualization)');
                return;
            }
            
            queue.push(item);
            operationCount++;
            addOperation(`Enqueued "${item}" to rear`);
            input.value = '';
            updateDisplay();
        }

        function dequeue() {
            if (queue.length === 0) {
                alert('Queue is empty! Nothing to dequeue.');
                return;
            }
            
            const item = queue.shift();
            operationCount++;
            addOperation(`Dequeued "${item}" from front`);
            
            // Add animation effect
            const queueBox = document.getElementById('queueBox');
            const firstItem = queueBox.querySelector('.queue-item');
            if (firstItem) {
                firstItem.classList.add('removing');
                setTimeout(updateDisplay, 500);
            } else {
                updateDisplay();
            }
        }

        function clearQueue() {
            queue = [];
            operationCount++;
            addOperation('Cleared entire queue');
            updateDisplay();
        }

        function addExample() {
            const examples = ['A', 'B', 'C', 'D'];
            examples.forEach(item => {
                if (queue.length < 10) {
                    queue.push(item);
                }
            });
            operationCount++;
            addOperation('Added example items: A, B, C, D');
            updateDisplay();
        }

        // Allow Enter key to enqueue
        document.getElementById('itemInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                enqueue();
            }
        });

        // Initialize display
        updateDisplay();
    </script>
</body>
</html>
