<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Multi-Step Registration Form</title>
    <link rel="stylesheet" href="form-style.css">
</head>
<body>
    <div class="container">
        <div class="form-wrapper">
            <!-- Progress Indicator -->
            <div class="progress-indicator">
                <div class="step active" data-step="1">
                    <span class="step-number">1</span>
                    <span class="step-label">Personal Info</span>
                </div>
                <div class="progress-line"></div>
                <div class="step" data-step="2">
                    <span class="step-number">2</span>
                    <span class="step-label">Account Details</span>
                </div>
                <div class="progress-line"></div>
                <div class="step" data-step="3">
                    <span class="step-number">3</span>
                    <span class="step-label">Confirmation</span>
                </div>
            </div>

            <!-- Form Container -->
            <form id="registrationForm" class="registration-form">
                <!-- Step 1: Personal Information -->
                <div id="step1" class="form-step active">
                    <h2>Personal Information</h2>
                    <p class="step-description">Tell us about yourself</p>

                    <div class="form-group">
                        <label for="name">Full Name *</label>
                        <input type="text" id="name" name="name" placeholder="Enter your full name" required>
                        <span class="error-message"></span>
                    </div>

                    <div class="form-group">
                        <label for="age">Age *</label>
                        <input type="number" id="age" name="age" placeholder="Enter your age" min="18" max="120" required>
                        <span class="error-message"></span>
                    </div>

                    <div class="form-group">
                        <label for="phone">Phone Number *</label>
                        <input type="tel" id="phone" name="phone" placeholder="(123) 456-7890" required>
                        <span class="error-message"></span>
                    </div>

                    <div class="form-actions">
                        <button type="button" class="btn btn-secondary" disabled>Back</button>
                        <button type="button" class="btn btn-primary next-btn">Next: Account Details</button>
                    </div>
                </div>

                <!-- Step 2: Account Details -->
                <div id="step2" class="form-step">
                    <h2>Account Details</h2>
                    <p class="step-description">Create your account credentials</p>

                    <div class="form-group">
                        <label for="email">Email Address *</label>
                        <input type="email" id="email" name="email" placeholder="your.email@example.com" required>
                        <span class="error-message"></span>
                    </div>

                    <div class="form-group">
                        <label for="password">Password *</label>
                        <div class="password-input-wrapper">
                            <input type="password" id="password" name="password" placeholder="Enter a strong password" required>
                            <span class="toggle-password">👁️</span>
                        </div>
                        <div class="password-strength">
                            <div class="strength-bar"></div>
                            <span class="strength-text">Password strength: <strong id="strengthLevel">Weak</strong></span>
                        </div>
                        <span class="error-message"></span>
                    </div>

                    <div class="form-group">
                        <label for="confirmPassword">Confirm Password *</label>
                        <div class="password-input-wrapper">
                            <input type="password" id="confirmPassword" name="confirmPassword" placeholder="Re-enter your password" required>
                            <span class="toggle-confirm-password">👁️</span>
                        </div>
                        <span class="error-message"></span>
                    </div>

                    <div class="form-actions">
                        <button type="button" class="btn btn-secondary prev-btn">Back: Personal Info</button>
                        <button type="button" class="btn btn-primary next-btn">Next: Review</button>
                    </div>
                </div>

                <!-- Step 3: Confirmation -->
                <div id="step3" class="form-step">
                    <h2>Review Your Information</h2>
                    <p class="step-description">Please verify all details before submitting</p>

                    <div class="summary-section">
                        <h3>Personal Information</h3>
                        <div class="summary-item">
                            <span class="summary-label">Name:</span>
                            <span id="summaryName" class="summary-value"></span>
                        </div>
                        <div class="summary-item">
                            <span class="summary-label">Age:</span>
                            <span id="summaryAge" class="summary-value"></span>
                        </div>
                        <div class="summary-item">
                            <span class="summary-label">Phone:</span>
                            <span id="summaryPhone" class="summary-value"></span>
                        </div>
                    </div>

                    <div class="summary-section">
                        <h3>Account Information</h3>
                        <div class="summary-item">
                            <span class="summary-label">Email:</span>
                            <span id="summaryEmail" class="summary-value"></span>
                        </div>
                        <div class="summary-item">
                            <span class="summary-label">Password:</span>
                            <span class="summary-value">••••••••</span>
                        </div>
                    </div>

                    <div class="confirmation-checkbox">
                        <input type="checkbox" id="agreeTerms" required>
                        <label for="agreeTerms">I agree to the Terms and Conditions and Privacy Policy</label>
                    </div>

                    <div class="form-actions">
                        <button type="button" class="btn btn-secondary prev-btn">Back: Account Details</button>
                        <button type="submit" class="btn btn-success">Submit Registration</button>
                    </div>
                </div>
            </form>
        </div>

        <!-- Saved Entries Section -->
        <div class="saved-entries-section">
            <h2>Saved Registrations</h2>
            <div class="entries-info">
                <p id="entriesCount">No entries saved yet</p>
                <button id="clearAllBtn" class="btn btn-danger small" style="display:none;">Clear All</button>
            </div>
            <div id="entriesTable" class="entries-table-wrapper" style="display:none;">
                <table class="entries-table">
                    <thead>
                        <tr>
                            <th>Name</th>
                            <th>Email</th>
                            <th>Phone</th>
                            <th>Age</th>
                            <th>Submitted</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="entriesTableBody">
                        <!-- Entries will be dynamically inserted here -->
                    </tbody>
                </table>
            </div>
        </div>
    </div>

    <script src="form-script.js"></script>
</body>
</html>
