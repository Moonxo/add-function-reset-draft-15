# add-function-reset-draft-15
function resetMyGarage() external override {
        delete garages[msg.sender];
    }
