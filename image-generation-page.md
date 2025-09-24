<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Image Generation - RUNIODEV Studio</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f0f23 100%);
            color: white;
            min-height: 100vh;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        .back-link {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            color: #8b5cf6;
            text-decoration: none;
            margin-bottom: 30px;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .back-link:hover {
            color: #ec4899;
            transform: translateX(-5px);
        }

        .page-header {
            text-align: center;
            margin-bottom: 50px;
        }

        .page-title {
            font-size: clamp(2.5rem, 6vw, 4rem);
            font-weight: 900;
            margin-bottom: 15px;
            background: linear-gradient(45deg, #8b5cf6, #ec4899, #06b6d4);
            background-size: 300% 300%;
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: gradientShift 6s ease infinite;
        }

        .page-subtitle {
            font-size: 18px;
            color: rgba(255, 255, 255, 0.7);
            max-width: 600px;
            margin: 0 auto;
            line-height: 1.6;
        }

        .form-container {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 40px;
            margin-bottom: 30px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: white;
        }

        .required {
            color: #ec4899;
        }

        .form-input, .form-select, .form-textarea {
            width: 100%;
            padding: 16px 20px;
            background: rgba(255, 255, 255, 0.08);
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            color: white;
            font-size: 16px;
            font-family: inherit;
            transition: all 0.3s ease;
        }

        .form-input:focus, .form-select:focus, .form-textarea:focus {
            outline: none;
            border-color: #8b5cf6;
            background: rgba(255, 255, 255, 0.12);
            box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.1);
        }

        .form-input::placeholder, .form-textarea::placeholder {
            color: rgba(255, 255, 255, 0.4);
        }

        .form-textarea {
            min-height: 120px;
            resize: vertical;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .submit-button {
            width: 100%;
            padding: 18px 24px;
            background: linear-gradient(45deg, #8b5cf6, #ec4899);
            border: none;
            border-radius: 12px;
            color: white;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .submit-button:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(139, 92, 246, 0.4);
        }

        .submit-button:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        .result-container {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 40px;
            text-align: center;
            display: none;
        }

        .loading-spinner {
            width: 40px;
            height: 40px;
            border: 4px solid rgba(255, 255, 255, 0.1);
            border-left: 4px solid #8b5cf6;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        .status-message {
            font-size: 18px;
            margin-bottom: 20px;
        }

        .success-message {
            color: #10b981;
        }

        .error-message {
            color: #ef4444;
        }

        .char-counter {
            text-align: right;
            font-size: 12px;
            color: rgba(255, 255, 255, 0.5);
            margin-top: 5px;
        }

        .char-counter.warning {
            color: #f59e0b;
        }

        .char-counter.danger {
            color: #ef4444;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @keyframes gradientShift {
            0%, 100% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
        }

        @media (max-width: 768px) {
            .form-row {
                grid-template-columns: 1fr;
            }
            
            .form-container {
                padding: 30px 20px;
            }
            
            .container {
                padding: 20px 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <a href="../index.html" class="back-link">
            ← Back to Studio
        </a>
        
        <div class="page-header">
            <h1 class="page-title">🎨 AI Image Generation</h1>
            <p class="page-subtitle">
                Transform your ideas into stunning visuals with advanced AI technology. 
                Create professional-quality images in seconds.
            </p>
        </div>
        
        <div class="form-container">
            <form id="imageForm">
                <div class="form-group">
                    <label for="prompt" class="form-label">
                        Image Description <span class="required">*</span>
                    </label>
                    <textarea 
                        id="prompt" 
                        name="prompt" 
                        class="form-textarea" 
                        placeholder="Describe the image you want to create in detail... (e.g., 'A majestic mountain landscape at sunset with a crystal clear lake reflecting the golden sky')"
                        required
                        maxlength="500"
                    ></textarea>
                    <div class="char-counter" id="charCounter">0/500 characters</div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="style" class="form-label">Art Style</label>
                        <select id="style" name="style" class="form-select">
                            <option value="realistic">Photorealistic</option>
                            <option value="artistic">Artistic</option>
                            <option value="digital-art">Digital Art</option>
                            <option value="oil-painting">Oil Painting</option>
                            <option value="watercolor">Watercolor</option>
                            <option value="sketch">Sketch</option>
                            <option value="cartoon">Cartoon</option>
                            <option value="anime">Anime</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="aspectRatio" class="form-label">Aspect Ratio</label>
                        <select id="aspectRatio" name="aspectRatio" class="form-select">
                            <option value="1:1">Square (1:1)</option>
                            <option value="16:9">Landscape (16:9)</option>
                            <option value="9:16">Portrait (9:16)</option>
                            <option value="4:3">Standard (4:3)</option>
                            <option value="3:4">Portrait (3:4)</option>
                        </select>
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="quality" class="form-label">Quality</label>
                        <select id="quality" name="quality" class="form-select">
                            <option value="standard">Standard</option>
                            <option value="high">High Quality</option>
                            <option value="ultra">Ultra HD</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="mood" class="form-label">Mood/Atmosphere</label>
                        <select id="mood" name="mood" class="form-select">
                            <option value="">Default</option>
                            <option value="bright">Bright & Cheerful</option>
                            <option value="dark">Dark & Moody</option>
                            <option value="warm">Warm & Cozy</option>
                            <option value="cold">Cool & Fresh</option>
                            <option value="dramatic">Dramatic</option>
                            <option value="peaceful">Peaceful</option>
                        </select>
                    </div>
                </div>
                
                <button type="submit" class="submit-button">
                    <span>🎨 Generate Image</span>
                </button>
            </form>
        </div>
        
        <div class="result-container" id="resultContainer">
            <div id="loadingState">
                <div class="loading-spinner"></div>
                <div class="status-message">Creating your masterpiece...</div>
            </div>
            <div id="successState" class="success-message" style="display: none;">
                ✅ Your image generation request has been submitted successfully!
            </div>
            <div id="errorState" class="error-message" style="display: none;">
                ❌ Something went wrong. Please try again.
            </div>
        </div>
    </div>

    <script>
        // Character counter
        const promptTextarea = document.getElementById('prompt');
        const charCounter = document.getElementById('charCounter');

        promptTextarea.addEventListener('input', function() {
            const length = this.value.length;
            const maxLength = parseInt(this.getAttribute('maxlength'));
            
            charCounter.textContent = `${length}/${maxLength} characters`;
            
            if (length > maxLength * 0.9) {
                charCounter.className = 'char-counter danger';
            } else if (length > maxLength * 0.8) {
                charCounter.className = 'char-counter warning';
            } else {
                charCounter.className = 'char-counter';
            }
        });

        // Form submission
        document.getElementById('imageForm').addEventListener('submit', async function(e) {
            e.preventDefault();
            
            const formData = new FormData(e.target);
            const data = Object.fromEntries(formData.entries());
            
            const submitButton = e.target.querySelector('.submit-button');
            const resultContainer = document.getElementById('resultContainer');
            const loadingState = document.getElementById('loadingState');
            const successState = document.getElementById('successState');
            const errorState = document.getElementById('errorState');
            
            // Reset states
            submitButton.disabled = true;
            submitButton.innerHTML = '<span>🔄 Generating...</span>';
            resultContainer.style.display = 'block';
            loadingState.style.display = 'block';
            successState.style.display = 'none';
            errorState.style.display = 'none';
            
            try {
                const payload = {
                    ...data,
                    requestId: 'img_' + Date.now(),
                    timestamp: new Date().toISOString(),
                    service: 'image-generation'
                };
                
                const response = await fetch('https://agent.runiodev.cloud/webhook/image-generation', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify(payload)
                });
                
                if (response.ok) {
                    loadingState.style.display = 'none';
                    successState.style.display = 'block';
                    
                    // Optional: Show additional success info
                    const result = await response.json().catch(() => ({}));
                    if (result.requestId) {
                        successState.innerHTML = `✅ Request submitted! ID: ${result.requestId}`;
                    }
                } else {
                    throw new Error(`HTTP ${response.status}`);
                }
                
            } catch (error) {
                console.error('Submission error:', error);
                loadingState.style.display = 'none';
                errorState.style.display = 'block';
                errorState.textContent = `❌ Error: ${error.message}. Please check your connection and try again.`;
            } finally {
                submitButton.disabled = false;
                submitButton.innerHTML = '<span>🎨 Generate Image</span>';
            }
        });

        // Auto-resize textarea
        promptTextarea.addEventListener('input', function() {
            this.style.height = 'auto';
            this.style.height = Math.min(this.scrollHeight, 200) + 'px';
        });
    </script>
</body>
</html>